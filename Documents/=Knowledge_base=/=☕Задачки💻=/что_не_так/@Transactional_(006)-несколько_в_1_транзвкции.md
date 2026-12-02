## Фрагмент 6. PostgreSQL: несколько операций в одной транзакции + откат

```java
@Service
public class TransferService {
	
    private final AccountRepository accountRepository;
	
    public TransferService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }
	
    @Transactional
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        Account from = accountRepository.findById(fromId).orElseThrow();
        Account to = accountRepository.findById(toId).orElseThrow();
		
        if (from.getBalance().compareTo(amount) < 0) {
            throw new InsufficientFundsException();
        }
		
        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));
		
        accountRepository.save(from);
        accountRepository.save(to);
    }
}
```

### **Косяки:**
	
1. **`InsufficientFundsException` — checked или unchecked?** Если checked (наследует `Exception`), Spring по умолчанию **не откатит** транзакцию (rollback только на `RuntimeException`/`Error`). Нужно `@Transactional(rollbackFor = Exception.class)` или сделать исключение unchecked. Это ключевой пункт для middle+.
    
2. **Race condition** — два параллельных перевода прочитают одинаковый баланс. Нужен `@Lock(PESSIMISTIC_WRITE)` на `findById` или `@Version` (optimistic locking).
    
3. **`save(from)`/`save(to)` избыточны** — сущности в managed-состоянии, Hibernate сделает dirty checking. Не баг, но лишние вызовы (middle+ может упомянуть).
    
4. Нет проверки `amount > 0` — можно «перевести» отрицательную сумму (обогатиться).
    
5. Нет проверки `fromId != toId` — перевод самому себе (может быть допустимо, но стоит явно решить).

---
### **Красные флаги Middle+:**

- Не знает про rollback на checked exception (фрагмент 6) — пробел в Spring.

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
Вот минимальный фикс — закрываем откат на checked exception, race condition и валидацию суммы, не переписывая структуру.

```java
@Service
public class TransferService {

    private final AccountRepository accountRepository;

    public TransferService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    // 1. rollbackFor = Exception.class — чтобы checked-исключение тоже откатывало транзакцию
    @Transactional(rollbackFor = Exception.class)
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        // 4. Валидация суммы
        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
        // 5. Перевод самому себе
        if (fromId.equals(toId)) {
            throw new IllegalArgumentException("Cannot transfer to the same account");
        }

        // 2. Блокировка строк, чтобы два потока не прочитали одинаковый баланс
        Account from = accountRepository.findByIdWithLock(fromId)
                .orElseThrow(() -> new AccountNotFoundException(fromId));
        Account to = accountRepository.findByIdWithLock(toId)
                .orElseThrow(() -> new AccountNotFoundException(toId));

        if (from.getBalance().compareTo(amount) < 0) {
            throw new InsufficientFundsException(fromId);
        }

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        // 3. save() избыточны (dirty checking), но для минимального фикса оставляем —
        //    либо убираем оба, чтобы не было лишних вызовов
        accountRepository.save(from);
        accountRepository.save(to);
    }
}
```

---
### Что изменилось (минимально)

|#|Было|Стало|Зачем|
|---|---|---|---|
|1|`@Transactional`|`@Transactional(rollbackFor = Exception.class)`|Checked-исключение тоже откатывает транзакцию|
|2|`findById(...)`|`findByIdWithLock(...)`|Pessimistic lock → нет race condition|
|3|`orElseThrow()` без аргумента|`orElseThrow(() -> new AccountNotFoundException(id))`|Диагностика|
|4|Нет проверки суммы|`amount <= 0` → исключение|Нельзя перевести отрицательную сумму|
|5|Нет проверки `fromId != toId`|Явная проверка|Перевод самому себе запрещён (или разрешён — решается бизнесом)|

### Что нужно добавить в репозиторий

```java
public interface AccountRepository extends JpaRepository<Account, Long> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select a from Account a where a.id = :id")
    Optional<Account> findByIdWithLock(@Param("id") Long id);
}

```

### Про `save(from)` / `save(to)` (п)

В текущем коде они **избыточны**: сущности в managed-состоянии, Hibernate сделает dirty checking при коммите. Для «минимального фикса» можно просто **удалить обе строки** — поведение не изменится, но код станет чище:

```java
// accountRepository.save(from);  // не нужно — dirty checking
// accountRepository.save(to);    // не нужно — dirty checking
```

Однако если кандидат оставит `save()` — это не баг, просто лишние вызовы. Middle+ должен это **заметить**, но не обязан удалять (это стилистика).

### Важная оговорка для кандидата

`rollbackFor = Exception.class` — это **не** «лучшая практика», а вынужденная мера, если `InsufficientFundsException` checked. Правильнее — сделать его **unchecked** (наследовать от `RuntimeException`), тогда `rollbackFor` не нужен вообще:

```java
public class InsufficientFundsException extends RuntimeException {
    public InsufficientFundsException(Long accountId) {
        super("Insufficient funds on account " + accountId);
    }
}
```

Middle+ должен сказать: «Либо `rollbackFor`, либо unchecked-исключение — второе предпочтительнее, потому что checked-исключения в бизнес-логике — антипаттерн». Если кандидат предлагает только `rollbackFor` и не упоминает unchecked — это нормально, но не идеально.

### Про race condition (п)

`@Lock(PESSIMISTIC_WRITE)` — минимальный фикс. Альтернатива — `@Version` (optimistic locking) + обработка `OptimisticLockException` с ретраем. Для Middle+ достаточно назвать оба варианта и сказать, что pessimistic проще, но хуже масштабируется; optimistic — быстрее, но требует ретраев.

---
