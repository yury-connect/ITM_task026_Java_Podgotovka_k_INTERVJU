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
Вот минимальный фикс — убираем бесполезную аннотацию с private-метода и закрываем race condition на списании, не меняя структуру класса.
```java
@Service
public class InventoryService {

    private final InventoryRepository inventoryRepository;

    public InventoryService(InventoryRepository inventoryRepository) {
        this.inventoryRepository = inventoryRepository;
    }

    @Transactional
    public void reserve(Long productId, int qty) {
        // 1. Приватный метод больше не помечен @Transactional — аннотация всё равно игнорировалась
        decreaseStock(productId, qty);
    }

    // 2. @Transactional убран с private-метода (он бесполезен)
    private void decreaseStock(Long productId, int qty) {
        // 3. Блокировка строки, чтобы два потока не прочитали одинаковый quantity
        Inventory inv = inventoryRepository.findByIdWithLock(productId)
                .orElseThrow(() -> new InventoryNotFoundException(productId));

        // 4. Проверка на отрицательный остаток
        if (inv.getQuantity() < qty) {
            throw new InsufficientStockException(productId, inv.getQuantity(), qty);
        }

        inv.setQuantity(inv.getQuantity() - qty);
        inventoryRepository.save(inv);
    }
}
```

### Что изменилось (минимально)

|#|Было|Стало|Зачем|
|---|---|---|---|
|1|`@Transactional` на `private decreaseStock`|Аннотация убрана|Она и так не работала (private не проксируется) — убираем «мёртвый код»|
|2|`findById(...)`|`findByIdWithLock(...)`|Закрываем race condition (pessimistic lock)|
|3|Нет проверки остатка|`if (inv.getQuantity() < qty) throw ...`|Нельзя уйти в минус|

### Что нужно добавить в репозиторий (одна строка)

```java
public interface InventoryRepository extends JpaRepository<Inventory, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select i from Inventory i where i.id = :id")
    Optional<Inventory> findByIdWithLock(@Param("id") Long id);
}
```

### Альтернативный минимальный фикс (без `@Lock`, через атомарный UPDATE)

Если не хочется менять репозиторий — можно сделать атомарный апдейт одним запросом (тогда race condition закрывается на уровне БД):

```java
@Modifying
@Query("update Inventory i set i.quantity = i.quantity - :qty " +
       "where i.id = :id and i.quantity >= :qty")
int decreaseStock(@Param("id") Long id, @Param("qty") int qty);
```

И в сервисе:
```java
@Transactional
public void reserve(Long productId, int qty) {
    int updated = inventoryRepository.decreaseStock(productId, qty);
    if (updated == 0) {
        throw new InsufficientStockException(productId, qty);
    }
}
```

Этот вариант даже лучше: один запрос, без чтения в память, race condition закрыт на уровне БД. Но он меняет сигнатуру метода — для «минимальных изменений» первый вариант (с `@Lock`) ближе к исходнику.

### Важная оговорка для кандидата

Ключевой момент: **`@Transactional` на private-методе — это не «транзакция не создастся вообще»**, а «аннотация игнорируется». Транзакция на `reserve` (public) всё равно создастся, и `decreaseStock` выполнится **внутри** неё. Проблема была бы, если бы `decreaseStock` вызывался из другого класса напрямую — тогда транзакции не было бы. Middle+ должен это чётко формулировать, иначе получается «поверхностное» знание.

---
