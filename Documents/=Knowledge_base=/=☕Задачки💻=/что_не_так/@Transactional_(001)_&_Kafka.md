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
