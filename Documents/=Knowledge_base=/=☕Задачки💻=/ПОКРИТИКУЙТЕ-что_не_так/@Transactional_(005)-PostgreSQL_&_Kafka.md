## Фрагмент 5. Kafka-консьюмер + запись в PostgreSQL (транзакция + идемпотентность)

```java
@Component
public class PaymentEventConsumer {

    private final PaymentRepository paymentRepository;

    public PaymentEventConsumer(PaymentRepository paymentRepository) {
    }

    @KafkaListener(topics = "payment-events", groupId = "payment-group")
    @Transactional
    public void onPaymentEvent(PaymentEvent event) {
        Payment payment = new Payment(event.getOrderId(), "PAID");
        paymentRepository.save(payment);
    }
}
```

### **Косяки:**
	
1. **Нет идемпотентности** — при at-least-once событие придёт дважды → дубль платежа. Нужен unique constraint на `event_id`/`order_id` + обработка `DataIntegrityViolationException`.
    
2. **`@Transactional` + Kafka listener**: коммит оффсета и коммит БД — две разные транзакции. Если БД закоммитилась, а оффсет не закоммитился (или наоборот) — рассинхрон. Для Middle+ достаточно сказать: «нет гарантии exactly-once, нужна идемпотентность на уровне БД».
    
3. **Нет DLQ/error handler** — при исключении Kafka будет ретраить бесконечно, блокируя партицию.
    
4. **Конструктор пустой** — `paymentRepository` не присвоен (баг компиляции/`NullPointerException`). Это «проверка на внимательность»: middle+ должен заметить, что поле `final` и не инициализировано. (Можно оставить как лёгкую закладку — если кандидат не заметит, это не критично, но плюс.)
    
5. Нет логирования/trace-id.

---
**Красные флаги Middle+:**

- Не упоминает идемпотентность в Kafka-консьюмере (фрагмент 5).

## Шпаргалка для оценки

|Фрагмент|Ключевой косяк (must find)|Доп. (плюс)|
|---|---|---|
|1|Dual write Kafka+БД|`send()` без обработки, идемпотентность|
|2|Self-invocation → нет транзакции|`orElseThrow()` без сообщения, атомарность|
|3|`@Transactional` на private|Race condition, отрицательный остаток|
|4|Нет идемпотентности консьюмера|DLQ, две транзакции (Kafka+БД), пустой конструктор|
|5|Checked exception → нет rollback|Race condition, `amount > 0`|
|6|`@Transactional` не покрывает MongoDB|Компенсация, дубликат email|







---
---
---
Вот минимальный фикс — закрываем идемпотентность, чиним конструктор и добавляем обработку ошибок, не переписывая архитектуру.

```java
@Component
public class PaymentEventConsumer {

    private final PaymentRepository paymentRepository;

    // 4. Конструктор теперь присваивает поле (было пустое тело)
    public PaymentEventConsumer(PaymentRepository paymentRepository) {
        this.paymentRepository = paymentRepository;
    }

    @KafkaListener(topics = "payment-events", groupId = "payment-group")
    @Transactional
    public void onPaymentEvent(PaymentEvent event) {
        // 1. Идемпотентность: проверяем, не обработано ли уже это событие
        if (paymentRepository.existsByEventId(event.getEventId())) {
            log.info("Event {} already processed, skipping", event.getEventId());
            return;
        }

        // 2. Уникальный eventId в сущности + unique constraint в БД
        Payment payment = new Payment(event.getOrderId(), "PAID", event.getEventId());
        try {
            paymentRepository.save(payment);
        } catch (DataIntegrityViolationException e) {
            // гонка: параллельный консьюмер успел вставить раньше — это ок
            log.warn("Duplicate payment for event {}, skipping", event.getEventId());
        }
    }
}
```

### Что изменилось (минимально)

|#|Было|Стало|Зачем|
|---|---|---|---|
|1|Нет проверки на дубль|`existsByEventId(...)` → `return`|Идемпотентность: повторное событие не создаёт дубль|
|2|`Payment` без `eventId`|`Payment(..., event.getEventId())` + unique constraint|Защита от гонки на уровне БД|
|3|Нет обработки `DataIntegrityViolationException`|`try/catch` с логом|Параллельный консьюмер не роняет обработку|
|4|Пустой конструктор|`this.paymentRepository = paymentRepository`|`final`-поле инициализировано, иначе `NullPointerException`|

### Что нужно добавить в репозиторий и сущность
```java
public interface PaymentRepository extends JpaRepository<Payment, Long> {
    boolean existsByEventId(String eventId);
}
```

```java
@Entity
@Table(uniqueConstraints = @UniqueConstraint(columnNames = "eventId"))
public class Payment {
    // ... поля
    private String eventId;
}
```

### Что осталось (и почему это ок для минимального фикса)

- **DLQ/error handler (п)** — настраивается на уровне `KafkaListenerContainerFactory` (`CommonErrorHandler` с `DeadLetterPublishingRecoverer`). Это конфигурация инфраструктуры, не «минимальный фикс» в коде консьюмера.
    
- **Две транзакции (Kafka + БД, п)** — гарантии exactly-once нет, но идемпотентность на уровне БД (unique constraint + `existsByEventId`) её компенсирует. Middle+ должен сказать: «exactly-once в Kafka+БД — иллюзия, закрываем идемпотентностью».
    
- **Логирование/trace-id (п)** — добавляется через MDC (`MDC.put("traceId", ...)`) и `logback`-паттерн, это инфраструктура.    

### Важная оговорка для кандидата

`existsByEventId` + `try/catch` — это **не** «идеальная идемпотентность», а минимальный рабочий вариант. Гонка между двумя консьюмерами закрывается **только** unique constraint в БД (второй `save` упадёт на `DataIntegrityViolationException`, и мы это глотаем с логом). Если кандидат предлагает только `existsBy...` без unique constraint — это красный флаг: гонка остаётся.

Ещё момент: `@Transactional` на консьюмере + коммит оффсета — две разные транзакции. Если БД закоммитилась, а оффсет — нет, событие придёт повторно, но идемпотентность его отсечёт. Middle+ должен это проговорить явно.

---
