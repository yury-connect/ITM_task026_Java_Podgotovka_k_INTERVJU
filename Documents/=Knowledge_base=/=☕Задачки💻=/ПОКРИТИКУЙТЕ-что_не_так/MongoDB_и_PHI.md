## Работа с MongoDB и PHI (security + N+1)

```java
@Repository
public class MedicalRecordRepository {
	
    private final MongoTemplate mongoTemplate;
	
    public List<MedicalRecord> findByPatientId(Long patientId) {
        Query query = new Query(Criteria.where("patientId").is(patientId));
        return mongoTemplate.find(query, MedicalRecord.class);
    }
	
    public void saveRecord(MedicalRecord record) {
        mongoTemplate.save(record);
    }
}

@Service
public class MedicalRecordService {
	
    private final MedicalRecordRepository repository;
    private final PatientRepository patientRepository;
	
    public List<MedicalRecordDto> getRecords(Long patientId) {
        List<MedicalRecord> records = repository.findByPatientId(patientId);
        return records.stream()
                .map(r -> new MedicalRecordDto(
                        r.getId(),
                        r.getDiagnosis(),
                        patientRepository.findById(r.getPatientId()).get().getName()))
                .collect(Collectors.toList());
    }
}
```

### **Что здесь не так:**

1. **N+1 запрос к `patientRepository`.** Для каждой записи — отдельный запрос к PostgreSQL. Нужно либо `findAllById` (батч), либо денормализация имени пациента в `MedicalRecord`, либо `@DBRef`/lookup (но осторожно с производительностью).
    
2. **`.get()` на `Optional` без проверки.** `NoSuchElementException` при отсутствии пациента. Нужен `orElseThrow(...)` с осмысленным исключением.
    
3. **Нет проверки прав доступа к PHI.** `getRecords(patientId)` вернёт записи любого пациента, если знать ID — IDOR (Insecure Direct Object Reference). Нужна проверка, что текущий пользователь (из SecurityContext) имеет право читать этого пациента (врач — только своих, пациент — только себя).
    
4. **Нет пагинации.** `findByPatientId` вернёт все записи — при большом объёме OOM/таймаут. Нужен `Pageable`/`limit`/`skip`.
    
5. **Нет индекса.** Если в MongoDB нет индекса на `patientId` — full collection scan. Кандидат должен упомянуть `@Indexed`/`createIndex`.
    
6. **`mongoTemplate.save` без аудита.** Для PHI нужен audit log (кто, когда, что читал/писал) — требование compliance (HIPAA/GDPR). Хотя бы `@LastModifiedDate`/`@CreatedBy`.
    
7. **Нет шифрования полей.** `diagnosis` — чувствительные данные; в MongoDB Enterprise есть field-level encryption, в Community — шифровать на уровне приложения (Jasypt/AES).
    
8. **Нет обработки `MongoException`** — при недоступности MongoDB сервис упадёт с 500 без fallback/кэша.

---
