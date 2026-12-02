## Тест с Testcontainers (типичные ошибки в тестах)

```java
@MicronautTest
@Testcontainers
class AppointmentServiceTest {

    @Container
    static PostgreSQLContainer<?> postgres = 
			    new PostgreSQLContainer<>("postgres:15");
	
    @Inject
    AppointmentService appointmentService;
	
    @Test
    void shouldCreateAppointment() {
        AppointmentRequest request = 
		        new AppointmentRequest(1L, 2L, LocalDateTime.now());
		
        Appointment result = appointmentService.createAppointment(request);
		
        assertNotNull(result);
        assertEquals(1L, result.getPatientId());
    }
	
    @Test
    void shouldNotCreateAppointmentForBusySlot() {
        AppointmentRequest request = 
		        new AppointmentRequest(1L, 2L, LocalDateTime.now());
        appointmentService.createAppointment(request);
	
        assertThrows(
		        Exception.class, 
				() -> appointmentService.createAppointment(request));
    }
}
```

### **Что здесь не так:**

1. **Testcontainers не подключён к приложению.** `@Container` поднимает контейнер, но `@MicronautTest` не знает про него — нужно `@Testcontainers` + `@DynamicPropertySource` (Spring) или `@Property(name = "datasources.default.url", value = "...")` / `TestPropertyProvider` (Micronaut), чтобы переопределить URL/логин/пароль. Иначе тест ходит в локальную БД или H2.
    
2. **`assertThrows(Exception.class, ...)` — слишком широко.** Поймает любой `Exception`, включая `NullPointerException`. Нужно конкретное исключение (`SlotAlreadyBookedException` / `DataIntegrityViolationException`).
    
3. **Нет очистки данных между тестами.** Второй тест зависит от состояния первого (или от остатков в БД). Нужен `@BeforeEach` с `TRUNCATE`/`deleteAll()` или `@Sql`.
    
4. **`LocalDateTime.now()` — недетерминированность.** Тест может упасть в полночь или при смене таймзоны. Нужен фиксированный `Clock` (инъекция `Clock` в сервис) или `LocalDateTime.of(2025, 1, 1, 10, 0)`.
    
5. **Нет проверки побочных эффектов.** Не проверяется, что событие улетело в Kafka (нет `@MockBean KafkaTemplate` / `KafkaTestUtils` или `EmbeddedKafka`), что запись реально в БД (не только возвращённый объект).
    
6. **Нет теста на идемпотентность** (повторный вызов с тем же idempotency key).
    
7. **`static PostgreSQLContainer` без `@TestInstance(PER_CLASS)`** — ок для static, но если бы был instance-контейнер — нужен `@TestInstance`. (Мелкий пункт.)
    
8. **Нет `@Transactional`/rollback** на тесте (если хотите изоляцию) — но с Testcontainers обычно чистят руками.    

---
