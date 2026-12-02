## Kafka-консьюмер уведомлений (*идемпотентность + коммит оффсета*)
```java
@Component
public class NotificationConsumer {

    private final NotificationRepository notificationRepository;

    @KafkaListener(
		    topics = "appointment-events", 
		    groupId = "notification-group")
    public void onAppointmentEvent(AppointmentEvent event) {
        Notification notification = new Notification();
        notification.setAppointmentId(event.getAppointmentId());
        notification.setMessage("Ваша запись подтверждена");
        notificationRepository.save(notification);
    }
}
```

### **Что здесь не так:**

1. **Нет идемпотентности.** При at-least-once доставке (а Kafka по умолчанию такая) событие может прийти дважды → дубль уведомления. Нужен уникальный `event_id` + проверка `existsByEventId` или unique constraint.
    
2. **Нет обработки исключений / DLQ.** Если `save` упадёт (например, БД недоступна), исключение пробросится, Kafka будет ретраить бесконечно (или до `max.poll.interval`), блокируя партицию. Нужен `DefaultErrorHandler` с `DeadLetterPublishingRecoverer` (Spring) / `@KafkaListener(errorHandler=...)` (Micronaut) — ретраи с backoff и DLQ.
    
3. **Коммит оффсета.** По умолчанию Spring коммитит после успешного возврата метода — это ок, но нужно явно указать `ackMode = MANUAL`/`enable.auto.commit=false` и коммитить после обработки, чтобы не потерять событие. Если стоит auto-commit — потеря при падении.
    
4. **Нет логирования и метрик.** Ни trace-id, ни счётчика обработанных/упавших событий — не диагностируешь инцидент (а он в резюме «участвовал в устранении production-инцидентов»).
    
5. **Событие без версии схемы.** При эволюции `AppointmentEvent` старые консьюмеры упадут. Нужен Schema Registry (Avro/Protobuf) или поле `version`.
    
6. **`@KafkaListener` — это Spring, а на проекте Micronaut.** Мелочь, но если кандидат не заметит несоответствие стеку — минус к внимательности. (В Micronaut аналог — `@KafkaListener` из micronaut-kafka, синтаксис похож, так что это скорее «проверка на внимательность».)

---
