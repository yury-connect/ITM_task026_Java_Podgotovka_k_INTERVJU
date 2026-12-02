## Фрагмент 7. MongoDB + PostgreSQL в одном методе (консистентность)

```java
@Service
public class ProfileService {
	
    private final UserRepository userRepository;        // PostgreSQL
    private final ProfileRepository profileRepository;  // MongoDB
	
    public ProfileService(UserRepository userRepository,
                          ProfileRepository profileRepository) {
        this.userRepository = userRepository;
        this.profileRepository = profileRepository;
    }
	
    @Transactional
    public void createUser(UserRequest request) {
        User user = userRepository.save(new User(request.getEmail()));
		
        Profile profile = new Profile(user.getId(), request.getBio());
        profileRepository.save(profile);
    }
}
```

### **Косяки:**
	
1. **`@Transactional` не покрывает MongoDB** — Spring-транзакция работает только с реляционной БД (через `PlatformTransactionManager` для PostgreSQL). `profileRepository.save()` выполнится **вне** транзакции. Если MongoDB упадёт — user останется без профиля, и отката не будет. Middle+ должен это назвать.
    
2. **Нет компенсации** — нужен либо Outbox/Saga, либо `try/catch` с удалением user при ошибке MongoDB (но это тоже не атомарно), либо сделать профиль опциональным (lazy creation).
    
3. **Нет проверки на дубликат email** — unique constraint в БД должен быть, но нужно обработать `DataIntegrityViolationException`.
    
4. Нет идемпотентности (повторный вызов создаст дубль или упадёт на unique).

---
**Красные флаги Middle+:**

- Считает, что `@Transactional` работает с MongoDB (фрагмент 7) — не понимает менеджеры транзакций.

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
