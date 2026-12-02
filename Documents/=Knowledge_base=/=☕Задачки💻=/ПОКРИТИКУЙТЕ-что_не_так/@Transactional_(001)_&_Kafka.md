## Сервис записи на приём (транзакции + Kafka)

```java
@Service
public class AppointmentService {
	
    private final AppointmentRepository appointmentRepository;
    private final KafkaTemplate<String, AppointmentEvent> kafkaTemplate;
	
    public AppointmentService(
			    AppointmentRepository appointmentRepository, 
			    KafkaTemplate<String, AppointmentEvent> kafkaTemplate) {
        this.appointmentRepository = appointmentRepository;
        this.kafkaTemplate = kafkaTemplate;
    }
	
    @Transactional
    public Appointment createAppointment(AppointmentRequest request) {
        Appointment appointment = new Appointment();
        appointment.setPatientId(request.getPatientId());
        appointment.setDoctorId(request.getDoctorId());
        appointment.setTime(request.getTime());
		
        Appointment saved = appointmentRepository.save(appointment);
		
        // отправляем событие в Kafka
        kafkaTemplate.send(
		        "appointment-events", 
		        new AppointmentEvent(saved.getId(), saved.getPatientId()));
		
        return saved;
    }
}
```

### **Что здесь не так?** (*кандидат должен назвать хотя бы 3–4 пункта*):
	
1. **Двойная запись (dual write) без Outbox.** `kafkaTemplate.send()` внутри `@Transactional` — это классическая проблема: если транзакция откатится после отправки, событие уже улетело (или наоборот — БД закоммитилась, а send упал). Правильно: Outbox pattern (таблица `outbox` в той же транзакции, отдельный поллер/CDC отправляет в Kafka) или transactional outbox через Debezium.
    
2. **Нет проверки результата `send()`.** `kafkaTemplate.send()` возвращает `CompletableFuture`; без `.get()`/`.whenComplete()` ошибка отправки теряется молча. В Micronaut/Kafka аналогично — нужен callback/`@EventListener` на `SendFailure`.
    
3. **Нет идемпотентности.** Повторный вызов `createAppointment` создаст дубль. Нужен idempotency key (заголовок запроса + unique constraint в БД) или проверка существующей записи.
    
4. **Нет валидации бизнес-правил.** Не проверяется, что `doctorId` существует, что слот свободен (race condition при двойном бронировании). Нужен `SELECT ... FOR UPDATE` или unique constraint на `(doctor_id, time)` + обработка `DataIntegrityViolationException`.
    
5. **`@Transactional` на public-методе в Spring** — ок, но если бы это был self-invocation или private — прокси не сработал бы. (Мелкий пункт, но хороший кандидат упомянет.)
    
6. **Событие отправляется с `patientId` в plaintext** — для PHI это нарушение (нужно маскировать/шифровать или слать только `appointmentId`).







---
---
---
Вот минимальный рефакторинг — правим только критичное, чтобы метод стал корректным, но не переписываем архитектуру целиком (Outbox — это уже «следующий шаг», его оставим как комментарий).
```java
@Service
public class AppointmentService {

    private final AppointmentRepository appointmentRepository;
    private final KafkaTemplate<String, AppointmentEvent> kafkaTemplate;
	
    public AppointmentService(
            AppointmentRepository appointmentRepository,
            KafkaTemplate<String, AppointmentEvent> kafkaTemplate) {
        this.appointmentRepository = appointmentRepository;
        this.kafkaTemplate = kafkaTemplate;
    }
	
    @Transactional
    public Appointment createAppointment(AppointmentRequest request) {
        // 4. Валидация бизнес-правил + защита от двойного бронирования
        if (appointmentRepository.existsByDoctorIdAndTime(
                request.getDoctorId(), request.getTime())) {
            throw new SlotAlreadyBookedException(
		            request.getDoctorId(), request.getTime());
        }

        Appointment appointment = new Appointment();
        appointment.setPatientId(request.getPatientId());
        appointment.setDoctorId(request.getDoctorId());
        appointment.setTime(request.getTime());

        Appointment saved = appointmentRepository.save(appointment);

        // 5. Отправляем событие ПОСЛЕ коммита, а не внутри транзакции
        //    (минимальный фикс dual write без Outbox)
        TransactionSynchronizationManager.registerSynchronization(
                new TransactionSynchronization() {
                    @Override
                    public void afterCommit() {
                        // 6. Не шлём PHI — только id
                        // 2. Обрабатываем результат send()
                        kafkaTemplate.send(
		                        "appointment-events", 
		                        new AppointmentEvent(saved.getId()))
                                .whenComplete((result, ex) -> {
                                    if (ex != null) {
                                        // логируем; при Outbox — сохранили бы в таблицу
                                        log.error("Failed to send appointment event {}",
                                                saved.getId(), ex);
                                    }
                                });
                    }
                });

        return saved;
    }
}
```

### Что именно изменилось (минимально)

|#|Было|Стало|Зачем|
|---|---|---|---|
|1|`kafkaTemplate.send()` прямо в методе|`send()` в `afterCommit()`|Убирает dual write: событие уходит только если БД закоммитилась|
|2|`send()` без обработки|`.whenComplete(...)` + лог|Ошибка отправки не теряется молча|
|3|`patientId` в событии|только `appointmentId`|Не светим PHI в Kafka|
|4|Нет проверки слота|`existsByDoctorIdAndTime` → исключение|Защита от двойного бронирования (на уровне приложения)|
|5|—|`@Transactional` остался на public-методе|Ок, прокси сработает|

### Что осталось «за кадром» (и почему это ок для минимального фикса)

- **Идемпотентность** (п) — минимально решается `idempotency key` в заголовке + unique constraint в БД. Это уже изменение схемы и API — не «минимально».
    
- **Race condition на слоте** — `existsBy...` всё ещё имеет окно гонки. Полный фикс — unique constraint `(doctor_id, time)` в БД + обработка `DataIntegrityViolationException`. Это DDL-изменение, поэтому оставляем как «следующий шаг».
    
- **Outbox** — правильное решение dual write, но требует новую таблицу и поллер. Для минимального фикса хватает `afterCommit()` (с оговоркой: если приложение упадёт между коммитом и `send()` — событие потеряется; Outbox это закрывает).    

### Важная оговорка для кандидата

`afterCommit()` — это **не** полноценная замена Outbox. Если процесс умрёт сразу после коммита БД и до `send()`, событие потеряется. Middle+ должен это понимать и сказать: «для гарантии доставки нужен Outbox, `afterCommit` — минимальный фикс от dual write».
