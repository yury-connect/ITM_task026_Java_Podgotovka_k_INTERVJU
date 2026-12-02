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

- Не знает про rollback на checked exception (фрагмент 5) — пробел в Spring.

---
