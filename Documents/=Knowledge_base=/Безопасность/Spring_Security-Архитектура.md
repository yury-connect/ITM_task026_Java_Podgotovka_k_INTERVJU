Архитектура Spring Security ==целиком построена поверх **стандартных Servlet-фильтров**== (`jakarta.servlet.Filter`). Когда HTTP-запрос прилетает в приложение (например, в Tomcat), он проходит через цепочку фильтров еще **до того**, как попадет в `DispatcherServlet` и ваши `@RestController`.

Главная задача этой цепочки — не пропустить неавторизованный запрос к бизнес-логике, а если запрос легитимный, заполнить `SecurityContext` данными о пользователе.

---
## 1. Мост между `Servlet-контейнером` и `Spring Context`

Servlet-контейнер (Tomcat) ничего не знает о Spring-бинах, а Spring-бинам нужен доступ к зависимостям (`UserDetailsService`, `JwtDecoder` и т.д.). Чтобы их подружить, используется матрешка из трех компонентов:

1. **`DelegatingFilterProxy`** — стандартный Servlet-фильтр, который регистрируется в контейнере. Он не содержит логики безопасности, а просто перехватывает запрос и делегирует его Spring-бину по имени `springSecurityFilterChain`.
2. **`FilterChainProxy`** — это и есть тот самый главный Spring-бин. Он хранит в себе список всех настроенных в приложении цепочек безопасности (`List<SecurityFilterChain>`).
3. **`SecurityFilterChain`** — интерфейс, определяющий, какие именно фильтры и в каком порядке применить к конкретному запросу (проверяется через `RequestMatcher`, например, `/api/**` vs `/admin/**`). _Важно: срабатывает только **первая** подошедшая цепочка._

---
## 2. Как запрос идет внутри цепочки (*Ключевые фильтры*)

Внутри `SecurityFilterChain` обычно находится от 10 до 15 встроенных фильтров в строго заданном порядке (`FilterOrderRegistration`). Для собеседования уровня Middle достаточно уверенно знать 5–6 ключевых этапов прохождения запроса:

1. **`SecurityContextHolderFilter`** (ранее `SecurityContextPersistenceFilter`)  
    В начале запроса достает `SecurityContext` из хранилища (например, из HTTP-сессии) и кладет его в `SecurityContextHolder` (по умолчанию внутри `ThreadLocal`). В конце запроса — очищает `ThreadLocal`, чтобы данные не утекли в другой запрос при переиспользовании потока из пула Tomcat.
2. **`CorsFilter` / `CsrfFilter`**  
    Проверяет заголовки CORS и валидирует CSRF-токен для мутирующих запросов (`POST`, `PUT`, `DELETE`), если включена защита от CSRF.
3. **Фильтры аутентификации** (например, `UsernamePasswordAuthenticationFilter`, `BearerTokenAuthenticationFilter` или ваш кастомный `JwtAuthFilter`)  
    Пытаются извлечь учетные данные из запроса (логин/пароль из формы или токен из заголовка `Authorization: Bearer ...`).
    - Если данных нет — фильтр молча пропускает запрос дальше (возможно, эндпоинт публичный).
    - Если данные есть — создает неаутентифицированный объект `Authentication` и передает его в **`AuthenticationManager`** (`ProviderManager`), который перебирает доступные `AuthenticationProvider` (например, `DaoAuthenticationProvider` для БД).
    - При успехе заполненный `Authentication` (с ролями и `Principal`) сохраняется в `SecurityContextHolder`.
4. **`AnonymousAuthenticationFilter`**  
    Если до этого этапа никто не аутентифицировал пользователя, этот фильтр создает `AnonymousAuthenticationToken`. В Spring Security даже анонимный пользователь представлен объектом `Authentication`, а не `null`.
5. **`ExceptionTranslationFilter`**  
    Оборачивает вызов следующего фильтра в блок `try-catch`. Он ловит только два типа исключений, выброшенных ниже по цепочке:
    - `AuthenticationException` -> запускает `AuthenticationEntryPoint` (обычно возвращает HTTP `401 Unauthorized`).
    - `AccessDeniedException` -> запускает `AccessDeniedHandler` (возвращает HTTP `403 Forbidden`).
6. **`AuthorizationFilter`** (ранее `FilterSecurityInterceptor`)  
    **Финальный страж перед контроллером.** Обращается к `AuthorizationManager`, проверяет правила доступа из конфига (`requestMatchers("/admin/**").hasRole("ADMIN")`) против текущего объекта `Authentication` в `SecurityContextHolder`. Если прав не хватает — кидает `AccessDeniedException`, который ловит предыдущий фильтр (`ExceptionTranslationFilter`).

---
## 3. Частые вопросы и подвохи на Middle-собеседовании

| Вопрос                                                                                                                                                          | Суть правильного ответа                                                                                                                                                                                                                                                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Почему свой `JwtFilter` регистрируют через `addFilterBefore(..., UsernamePasswordAuthentication`<br>`Filter.class)`,<br> а не просто помечают `@Component`?** | Если пометить фильтр `@Component`, Spring Boot автоматически зарегистрирует его в общем пуле Servlet-фильтров контейнера. В итоге ваш фильтр выполнится **дважды**: один раз внутри `SecurityFilterChain`, а второй раз снаружи в общей цепочке Tomcat. Либо не ставят `@Component`, либо отключают авторегистрацию через `FilterRegistrationBean.setEnabled(false)`. |
| **Зачем нужен `DelegatingFilterProxy`,<br> если есть `FilterChainProxy`?**                                                                                      | Из-за разного жизненного цикла. Servlet-контейнер инициализирует фильтры при старте раньше, чем полностью поднимется `ApplicationContext` Spring. `DelegatingFilterProxy` позволяет отложить поиск бина `FilterChainProxy` до момента прихода первого реального HTTP-запроса.                                                                                         |
| **Чем отличается защита <br> на уровне фильтров<br> (`requestMatchers`) <br>от `@PreAuthorize`?**                                                               | `AuthorizationFilter` срабатывает **до** вызова контроллера на уровне URL. Аннотации `@PreAuthorize` / `@Secured` работают поверх **Spring AOP** (прокси вокруг бинов) уже **после** прохождения цепочки фильтров, непосредственно перед вызовом Java-метода.                                                                                                         |
| **Как сделать несколько <br>независимых цепочек <br>безопасности?**                                                                                             | Объявить несколько `@Bean SecurityFilterChain` с аннотацией `@Order(1)`, `@Order(2)` и указанием `http.securityMatcher("/api/**")` в каждой. Например, цепочка №1 для REST API (Stateless + JWT) и цепочка №2 для админки (Stateful + Form Login).                                                                                                                    |

Отлично разобрали внутренности Spring Security. Куда двинемся дальше в рамках подготовки?

- **JWT (Access + Refresh токены)** — как устроен, алгоритмы подписи, где хранить на фронте и как реализовать отзыв (logout)
- **OAuth 2.0 и OIDC** — разбор ролей, токенов и самого популярного потока Authorization Code + PKCE
- **Spring Core / Транзакции / Hibernate** — переключимся на другую классическую тему Java Middle собеседований