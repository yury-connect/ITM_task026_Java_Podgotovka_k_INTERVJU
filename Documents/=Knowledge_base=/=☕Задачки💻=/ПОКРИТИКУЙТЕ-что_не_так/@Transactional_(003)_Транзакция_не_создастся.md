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

- Не видит self-invocation (фрагмент 3) — это база.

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
Вот минимальный фикс — убираем self-invocation и делаем операцию атомарной, не меняя архитектуру.

```java
@Service
public class PaymentService {

    private final PaymentRepository paymentRepository;

    public PaymentService(PaymentRepository paymentRepository) {
        this.paymentRepository = paymentRepository;
    }

    @Transactional
    public void processPayment(Long orderId) {
        // 2. Вся операция теперь в одной транзакции
        Payment payment = new Payment(orderId, "PENDING");
        paymentRepository.save(payment);

        // 1. Вызов через this убран — логика инлайнится в тот же транзакционный метод
        //    (альтернатива: вынести в отдельный бин PaymentStatusUpdater)
        Payment saved = paymentRepository.findByOrderId(orderId)
                .orElseThrow(() -> new PaymentNotFoundException(orderId)); // 3. Сообщение
        saved.setStatus("PAID");
        paymentRepository.save(saved);
    }
}
```

### Что изменилось (минимально)

|#|Было|Стало|Зачем|
|---|---|---|---|
|1|`updateStatus()` вызывался через `this`|Логика инлайнена в `processPayment`|Self-invocation убран → `@Transactional` работает|
|2|`save(PENDING)` вне транзакции|Оба `save` в одном `@Transactional`|Атомарность: если что-то упадёт — откатится всё|
|3|`orElseThrow()` без аргумента|`orElseThrow(() -> new PaymentNotFoundException(orderId))`|Диагностика: видно, какой `orderId` не найден|

### Что осталось (и почему это ок для минимального фикса)

- **Проверка существования `orderId` (п)** — это FK-constraint на уровне БД + обработка `DataIntegrityViolationException`. Изменение схемы — не «минимально», оставляем как следующий шаг.
    
- **`paymentRepository.save(payment)` в начале** — формально избыточно, если бы мы сразу создавали `PAID`. Но бизнес-логика требует промежуточного `PENDING` (например, для аудита), поэтому оставляем.
    

### Альтернативный минимальный фикс (если нельзя инлайнить)

Если бизнес-логика требует отдельного метода `updateStatus` (например, он переиспользуется), то правильный минимальный фикс — **вынести его в отдельный бин**:

```java
@Service
public class PaymentStatusUpdater {
    private final PaymentRepository paymentRepository;
    public PaymentStatusUpdater(PaymentRepository paymentRepository) {
        this.paymentRepository = paymentRepository;
    }
    @Transactional
    public void updateStatus(Long orderId) {
        Payment payment = paymentRepository.findByOrderId(orderId)
                .orElseThrow(() -> new PaymentNotFoundException(orderId));
        payment.setStatus("PAID");
        paymentRepository.save(payment);
    }
}
@Service
public class PaymentService {
    private final PaymentRepository paymentRepository;
    private final PaymentStatusUpdater statusUpdater;
    public PaymentService(PaymentRepository paymentRepository,
                          PaymentStatusUpdater statusUpdater) {
        this.paymentRepository = paymentRepository;
        this.statusUpdater = statusUpdater;
    }
    @Transactional
    public void processPayment(Long orderId) {
        paymentRepository.save(new Payment(orderId, "PENDING"));
        statusUpdater.updateStatus(orderId); // вызов через прокси — транзакция работает
    }
}
```

Но для «минимальных изменений» первый вариант (инлайн) — самый короткий. Второй вариант — если кандидат настаивает на переиспользовании метода. Оба варианта корректны, разница в дизайне.

### Важная оговорка для кандидата

Self-invocation — это не «баг Spring», а следствие прокси-модели. Middle+ должен знать **три способа** фикса:

1. Инлайн (как в первом варианте).
    
2. Вынос в отдельный бин (как во втором).
    
3. `AopContext.currentProxy()` / self-injection (`@Lazy PaymentService self`) — но это антипаттерн, лучше не предлагать.

---
