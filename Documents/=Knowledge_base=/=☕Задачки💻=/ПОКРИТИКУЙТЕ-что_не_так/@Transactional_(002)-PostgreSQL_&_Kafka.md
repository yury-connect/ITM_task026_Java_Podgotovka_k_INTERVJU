## Фрагмент 002. <br>**Kafka** + **PostgreSQL** в одном методе *(dual write)*

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;
	
    public OrderService(
			    OrderRepository orderRepository, 
			    KafkaTemplate<String, OrderEvent> kafkaTemplate) {
        this.orderRepository = orderRepository;
        this.kafkaTemplate = kafkaTemplate;
    }
	
    @Transactional
    public Order createOrder(OrderRequest request) {
        Order order = new Order(
		        request.getProductId(), 
		        request.getQuantity());
        Order saved = orderRepository.save(order);
		
        kafkaTemplate.send("orders", new OrderEvent(saved.getId()));
        return saved;
    }
}
```

### **Косяки (Middle+ должен найти):**
	
1. **Dual write**: Kafka внутри `@Transactional` — событие может улететь, а транзакция откатиться (или наоборот). Для Middle+ достаточно назвать проблему и предложить Outbox / отправку после коммита (`TransactionSynchronization.afterCommit`).
    
2. **`send()` без обработки ошибок** — `CompletableFuture` игнорируется, ошибка отправки теряется.
    
3. **Нет идемпотентности** — повторный запрос создаст дубль заказа.
    
4. **`@Transactional` на public-методе — ок**, но если бы метод вызывался изнутри того же класса (`this.createOrder`), прокси не сработал бы (self-invocation).







---
---
---
Вот минимальный фикс — правим только критичное (dual write + обработка ошибки отправки), не трогая архитектуру и схему БД.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;
	
    public OrderService(
            OrderRepository orderRepository,
            KafkaTemplate<String, OrderEvent> kafkaTemplate) {
        this.orderRepository = orderRepository;
        this.kafkaTemplate = kafkaTemplate;
    }

    @Transactional
    public Order createOrder(OrderRequest request) {
        Order order = new Order(
                request.getProductId(),
                request.getQuantity());
        Order saved = orderRepository.save(order);
	
        // 1. Отправляем событие только после коммита транзакции
        TransactionSynchronizationManager.registerSynchronization(
                new TransactionSynchronization() {
                    @Override
                    public void afterCommit() {
                        // 2. Обрабатываем результат send()
                        kafkaTemplate.send(
	                        "orders", 
	                        new OrderEvent(saved.getId()))
                                .whenComplete((result, ex) -> {
                                    if (ex != null) {
                                        log.error(
	                                        "Failed to send order event {}",
                                                saved.getId(), ex);
                                    }
                                });
                    }
                });

        return saved;
    }
}
```

### Что изменилось (минимально)

|#|Было|Стало|Зачем|
|---|---|---|---|
|1|`kafkaTemplate.send()` внутри `@Transactional`|`send()` в `afterCommit()`|Убирает dual write: событие уходит только после успешного коммита БД|
|2|`send()` без обработки `CompletableFuture`|`.whenComplete(...)` + лог|Ошибка отправки не теряется молча|

### Что осталось (и почему это ок для минимального фикса)

- **Идемпотентность (п)** — требует `idempotency key` в API + unique constraint в БД. Это изменение схемы и контракта, не «минимально». Оставляем как следующий шаг.
    
- **Self-invocation (п)** — в текущем коде `createOrder` вызывается извне (через прокси), так что проблемы нет. Это был «мелкий пункт на будущее», править нечего.
    
- **`saved` в анонимном классе** — переменная должна быть effectively final. В данном коде `saved` присваивается один раз, так что компилятор пропустит. Если кандидат придерётся — можно вынести в `final Order savedFinal = saved;` перед регистрацией синхронизации, но это уже косметика.

### Оговорка для кандидата

`afterCommit()` — **не** полноценная замена Outbox. Если процесс упадёт между коммитом БД и `send()`, событие потеряется. Middle+ должен сказать: «для гарантии доставки нужен Outbox (таблица + поллер/CDC), `afterCommit` — минимальный фикс от dual write».

---
