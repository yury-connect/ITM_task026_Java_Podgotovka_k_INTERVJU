## Фрагмент 4. Транзакция не создастся (private/protected метод)

```java
@Service
public class InventoryService {

    private final InventoryRepository inventoryRepository;
	
    public InventoryService(InventoryRepository inventoryRepository) {
        this.inventoryRepository = inventoryRepository;
    }
	
    @Transactional
    public void reserve(Long productId, int qty) {
        decreaseStock(productId, qty);
    }
	
    @Transactional
    private void decreaseStock(Long productId, int qty) {
        Inventory inv = inventoryRepository.findById(productId).orElseThrow();
        inv.setQuantity(inv.getQuantity() - qty);
        inventoryRepository.save(inv);
    }
}
```

### **Косяки:**
	
1. **`@Transactional` на private-методе** — Spring (и Micronaut) не проксирует private-методы → аннотация игнорируется. Более того, `@Transactional` на private — это «мёртвый код».
    
2. Формально транзакция будет (на `reserve`, раз он public и вызывает private внутри), но **не** на `decreaseStock`. Если кандидат скажет «транзакции нет вообще» — он неправ, надо уточнить: транзакция есть на `reserve`, но на private-методе — нет. Хороший ответ: «private-метод не проксируется, аннотация бесполезна; логика выполнится в транзакции `reserve`, но если кто-то вызовет `decreaseStock` напрямую — транзакции не будет».
    
3. **`findById` без `@Lock`** — race condition при одновременном списании (два потока прочитают одинаковый `quantity`). Нужен `@Lock(PESSIMISTIC_WRITE)` или `UPDATE ... WHERE quantity >= qty` (атомарный апдейт).
    
4. Нет проверки, что `quantity - qty >= 0` — можно уйти в минус (хотя это скорее бизнес-логика, но middle+ должен заметить).

---
