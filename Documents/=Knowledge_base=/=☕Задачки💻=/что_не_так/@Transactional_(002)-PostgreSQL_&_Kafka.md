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
