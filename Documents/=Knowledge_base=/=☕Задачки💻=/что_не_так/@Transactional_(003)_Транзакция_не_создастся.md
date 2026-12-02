## Фрагмент 3. Транзакция не создастся (self-invocation)

```java
@Service
public class PaymentService {
	
    private final PaymentRepository paymentRepository;
	
    public PaymentService(PaymentRepository paymentRepository) {
        this.paymentRepository = paymentRepository;
    }
	
    public void processPayment(Long orderId) {
        paymentRepository.save(new Payment(orderId, "PENDING"));
        updateStatus(orderId); // вызов внутри класса
    }
	
    @Transactional
    public void updateStatus(Long orderId) {
        Payment payment = 
		        paymentRepository.findByOrderId(orderId).orElseThrow();
        payment.setStatus("PAID");
        paymentRepository.save(payment);
    }
}
```

### **Косяки:**
	
1. **Self-invocation**: вызов `updateStatus()` из `processPayment()` идёт через `this`, а не через прокси → `@Transactional` **не сработает**. Это классика, middle+ обязан поймать.
    
2. `paymentRepository.save(new Payment(...))` в `processPayment` **вне транзакции** — если `updateStatus` упадёт, `PENDING` останется (нет атомарности).
    
3. `orElseThrow()` без аргумента — плохо для диагностики, лучше с сообщением/исключением.
    
4. Нет проверки, что `orderId` существует — можно создать `Payment` на несуществующий заказ (FK должен ловить, но лучше явно).

---
### **Красные флаги Middle+:**

- Не видит self-invocation (фрагмент 2) — это база.

---
