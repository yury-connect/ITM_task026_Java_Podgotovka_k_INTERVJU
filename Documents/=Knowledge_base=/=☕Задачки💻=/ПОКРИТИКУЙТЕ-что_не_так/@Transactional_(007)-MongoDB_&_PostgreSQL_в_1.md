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
---
---
Вот минимальный фикс — закрываем консистентность через компенсацию и обработку дубликата email, не переписывая архитектуру (Outbox/Saga — следующий шаг).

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
	
    // 1. @Transactional оставляем только для PostgreSQL-части.
    //    Она НЕ покрывает MongoDB — это надо явно понимать.
    @Transactional
    public void createUser(UserRequest request) {
        User user;
        try {
            user = userRepository.save(new User(request.getEmail()));
        } catch (DataIntegrityViolationException e) {
            // 3. Дубликат email — обрабатываем явно
            throw new UserAlreadyExistsException(request.getEmail());
        }
	
        // 2. Компенсация: если MongoDB упадёт — удаляем user из PostgreSQL
        try {
            Profile profile = new Profile(user.getId(), request.getBio());
            profileRepository.save(profile);
        } catch (Exception e) {
            // компенсирующая операция — удаляем user
            // (в реальности лучше Outbox/Saga, но для минимального фикса — так)
            userRepository.deleteById(user.getId());
            throw new ProfileCreationException(user.getId(), e);
        }
    }
}
```

### Что изменилось (минимально)

|#|Было|Стало|Зачем|
|---|---|---|---|
|1|`save` без обработки дубликата|`try/catch DataIntegrityViolationException` → `UserAlreadyExistsException`|Явная обработка дубликата email|
|2|MongoDB `save` без компенсации|`try/catch` → `userRepository.deleteById(...)`|Компенсация: user не останется без профиля|
|3|`@Transactional` «как будто покрывает всё»|Оставлен, но с комментарием: покрывает только PostgreSQL|Явное понимание границ транзакции|

### Что нужно добавить (минимум)

```java
// В User — unique constraint на email
@Entity
@Table(uniqueConstraints = @UniqueConstraint(columnNames = "email"))
public class User { ... }
```

### Что осталось (и почему это ок для минимального фикса)

- **Outbox/Saga (п)** — правильное решение, но требует новую таблицу + поллер/CDC. Для минимального фикса компенсация через `deleteById` достаточна (с оговоркой: если `deleteById` тоже упадёт — user останется без профиля; в реальности нужен retry/Outbox).
    
- **Идемпотентность (п)** — закрывается unique constraint на email (повторный вызов упадёт на `DataIntegrityViolationException` → `UserAlreadyExistsException`). Для минимального фикса этого достаточно.
    
- **Lazy creation профиля** — альтернатива компенсации: создавать профиль при первом чтении. Но это меняет бизнес-логику, не «минимально».    

### Важная оговорка для кандидата

Ключевой момент: **`@Transactional` в Spring работает только с теми `PlatformTransactionManager`, которые зарегистрированы**. Если в приложении есть только `DataSourceTransactionManager` (PostgreSQL), то MongoDB-операции **не попадут** в транзакцию. Если кандидат говорит «MongoDB тоже откатится» — это красный флаг: он не понимает, как работает `PlatformTransactionManager`.

Правильные варианты (Middle+ должен назвать хотя бы один):

1. **Компенсация** (как в фиксе) — минимально, но не атомарно.
    
2. **Outbox/Saga** — правильно, но сложнее.
    
3. **MongoDB transactions** (если replica set) — но это не откатит PostgreSQL, так что проблема остаётся.
    
4. **Сделать профиль опциональным** (lazy creation) — меняет бизнес-логику, но убирает проблему.    

Если кандидат говорит «добавим `@Transactional` на MongoDB» — это неверно: одна аннотация не объединит два разных `PlatformTransactionManager` в одну атомарную транзакцию (без XA/JTA, которое в микросервисах — антипаттерн).

### Альтернативный минимальный фикс (lazy creation)

Если бизнес позволяет — можно вообще убрать создание профиля из `createUser` и создавать его при первом чтении:
```java
@Transactional
public void createUser(UserRequest request) {
    userRepository.save(new User(request.getEmail()));
    // профиль создаётся lazy при первом чтении
}
```

Это самый простой фикс, но меняет поведение (профиль может отсутствовать). Для «минимальных изменений» первый вариант (компенсация) ближе к исходнику.

---
