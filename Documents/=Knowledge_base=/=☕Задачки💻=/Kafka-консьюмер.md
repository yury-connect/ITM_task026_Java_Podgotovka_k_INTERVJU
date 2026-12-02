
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

