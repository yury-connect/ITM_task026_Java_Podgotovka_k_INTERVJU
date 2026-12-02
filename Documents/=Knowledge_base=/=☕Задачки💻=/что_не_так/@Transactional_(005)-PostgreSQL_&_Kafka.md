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

- Не упоминает идемпотентность в Kafka-консьюмере (фрагмент 4).

---
