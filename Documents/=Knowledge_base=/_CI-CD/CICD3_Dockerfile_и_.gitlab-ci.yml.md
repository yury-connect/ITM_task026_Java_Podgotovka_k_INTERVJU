# `Dockerfile` и `.gitlab-ci.yml` для Spring Boot

Ниже приведены эталонные, продакшен-ориентированные примеры `Dockerfile` и `.gitlab-ci.yml` для Spring Boot (Java 21+, Maven). Эти конфигурации отражают все лучшие практики, которые спрашивают на уровне **Middle**: слоистую сборку, безопасность, кеширование и иммутабельность артефактов.

---
## 1. Правильный `Dockerfile` для Spring Boot
Главная ошибка новичков — делать `COPY target/*.jar app.jar` в один слой на образе с полным JDK. На собеседовании от Middle ожидают **Multi-stage build**, разделение на **Spring Boot Layers**, запуск от **non-root пользователя** и **настройку памяти JVM** под лимиты контейнера.
dockerfile

```dockerfile
# ==========================================
# Этап 1: Извлечение слоев из готового JAR
# ==========================================
FROM eclipse-temurin:21-jre-jammy AS builder
WORKDIR /app

# Копируем JAR, собранный на предыдущем шаге CI-пайплайна
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} application.jar

# Распаковываем JAR на 4 слоя (dependencies, spring-boot-loader, snapshot-dependencies, application)
# Это позволяет Docker кешировать тяжелые библиотеки и при изменении кода перекачивать только пару килобайт
RUN java -Djarmode=layertools -jar application.jar extract

# ==========================================
# Этап 2: Финальный легкий продакшен-образ
# ==========================================
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app

# 1. Безопасность: создаем непривилегированного пользователя (в прод нельзя ходить под root)
RUN groupadd --system spring && useradd --system --gid spring spring
USER spring:spring

# 2. Копируем слои строго в порядке от редко изменяемых к часто изменяемым
COPY --from=builder --chown=spring:spring /app/dependencies/ ./
COPY --from=builder --chown=spring:spring /app/spring-boot-loader/ ./
COPY --from=builder --chown=spring:spring /app/snapshot-dependencies/ ./
COPY --from=builder --chown=spring:spring /app/application/ ./

# 3. Настройка JVM для контейнера (Kubernetes):
# -XX:MaxRAMPercentage=75.0 — отдаем под Heap 75% памяти контейнера, оставляя 25% под Metaspace, стеки потоков и Direct Memory (защита от OOMKilled)
# -XX:+UseG1GC — современный сборщик мусора (по умолчанию в Java 21, но полезно знать)
# -Djava.security.egd — ускоряет генерацию случайных чисел (быстрее старт Spring)
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError -Djava.security.egd=file:/dev/./urandom"

EXPOSE 8080

# Запускаем через JarLauncher (актуальный пакет для Spring Boot 3.2+)
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

**Что спросят по этому файлу на собеседовании:**

1. _Зачем `JarLauncher` вместо `java -jar`?_ Чтобы не упаковывать всё обратно в единый архив и сохранить преимущества кеширования слоев Docker.
2. _Зачем `-XX:+ExitOnOutOfMemoryError`?_ Если внутри JVM случится `OutOfMemoryError`, приложение может зависнуть в полурабочем состоянии. Этот флаг заставит процесс упасть немедленно, чтобы Kubernetes увидел падение и перезапустил под.
3. _Почему `MaxRAMPercentage`, а не `-Xmx`?_ Чтобы не хардкодить память в Dockerfile. Если в K8s увеличат лимит памяти пода с 1 ГБ до 2 ГБ, JVM автоматически подстроится.

---
## 2. Эталонный `.gitlab-ci.yml`
Этот пайплайн реализует весь цикл из видео: **Линтер/SAST/SCA → Тесты → Сборка → Сканирование Docker-образа → Деплой в Staging → Ручной релиз в Prod**.
yaml

```yaml
stages:
  - static-analysis   # Линтеры, SAST, проверка уязвимостей в зависимостях
  - test              # Unit и интеграционные тесты
  - build             # Компиляция JAR
  - package           # Сборка Docker-образа, сканирование (Trivy) и пуш в Registry
  - deploy-staging    # Автодеплой на тестовый стенд
  - deploy-prod       # Выкатка в прод (Continuous Delivery по кнопке)

variables:
  # Указываем Maven складывать зависимости в папку внутри проекта, чтобы GitLab мог их закешировать
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"
  MAVEN_CLI_OPTS: "--batch-mode --errors --fail-at-end --show-version"
  # Имя образа без тега latest — используем уникальный хэш коммита
  IMAGE_TAG: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

# Кешируем Maven-зависимости между запусками джоб и веток
cache:
  key: "${CI_COMMIT_REF_SLUG}"
  paths:
    - .m2/repository

# ------------------------------------------
# 1. СТАТИЧЕСКИЙ АНАЛИЗ И БЕЗОПАСНОСТЬ (До сборки)
# ------------------------------------------
code-quality-and-sast:
  stage: static-analysis
  image: maven:3.9.9-eclipse-temurin-21
  script:
    # Проверка стиля кода (Checkstyle/Spotless) и поиск багов (SpotBugs)
    - mvn $MAVEN_CLI_OPTS checkstyle:check spotbugs:check
    # Проверка зависимостей pom.xml на известные уязвимости (CVE)
    - mvn $MAVEN_CLI_OPTS org.owasp:dependency-check-maven:check -DfailBuildOnCVSS=7
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# ------------------------------------------
# 2. ТЕСТИРОВАНИЕ (Unit + Testcontainers)
# ------------------------------------------
unit-and-integration-tests:
  stage: test
  image: maven:3.9.9-eclipse-temurin-21
  # Поднимаем Docker-in-Docker (DinD), чтобы работали Testcontainers (PostgreSQL, Kafka и т.д.)
  services:
    - name: docker:27-dind
      command: ["--tls=false"]
  variables:
    DOCKER_HOST: "tcp://docker:2375"
    DOCKER_TLS_CERTDIR: ""
  script:
    # Запускаем тесты и собираем отчет о покрытии кода (JaCoCo)
    - mvn $MAVEN_CLI_OPTS verify
  artifacts:
    when: always
    reports:
      # GitLab красиво отобразит упавшие тесты прямо в интерфейсе Merge Request
      junit:
        - target/surefire-reports/TEST-*.xml
        - target/failsafe-reports/TEST-*.xml
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# ------------------------------------------
# 3. СБОРКА АРТЕФАКТА (JAR)
# ------------------------------------------
build-jar:
  stage: build
  image: maven:3.9.9-eclipse-temurin-21
  script:
    # Тесты уже прошли на предыдущем этапе, поэтому здесь пропускаем их (-DskipTests)
    - mvn $MAVEN_CLI_OPTS package -DskipTests
  artifacts:
    paths:
      - target/*.jar
    expire_in: 1 hour
  rules:
    # Собираем артефакт только при мерже в main (или при тегировании)
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# ------------------------------------------
# 4. СБОРКА DOCKER-ОБРАЗА, СКАНИРОВАНИЕ И ПУШ
# ------------------------------------------
build-and-scan-image:
  stage: package
  # Используем Kaniko вместо DinD: собирает образы безопаснее (без привилегированного режима)
  image:
    name: gcr.io/kaniko-project/executor:v1.23.2-debug
    entrypoint: [""]
  script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"${CI_REGISTRY}\":{\"auth\":\"$(printf "%s:%s" "${CI_REGISTRY_USER}" "${CI_REGISTRY_PASSWORD}" | base64 | tr -d '\n')\"}}}" > /kaniko/.docker/config.json
    # Собираем образ во временный tar-архив для проверки сканером ДО отправки в Registry
    - /kaniko/executor
      --context "${CI_PROJECT_DIR}"
      --dockerfile "${CI_PROJECT_DIR}/Dockerfile"
      --destination "${IMAGE_TAG}"
      --no-push
      --tar-path image.tar
  artifacts:
    paths:
      - image.tar
    expire_in: 30 mins
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

container-security-scan:
  stage: package
  needs: ["build-and-scan-image"]
  image:
    name: aquasec/trivy:latest
    entrypoint: [""]
  script:
    # Сканируем локальный tar-файл образа на критические уязвимости в ОС и библиотеках
    # Если найдены CRITICAL уязвимости — пайплайн падает, образ не попадает в Registry
    - trivy image --input image.tar --exit-code 1 --severity CRITICAL
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

push-to-registry:
  stage: package
  needs: ["build-and-scan-image", "container-security-scan"]
  image:
    name: gcr.io/go-containerregistry/crane:debug
    entrypoint: [""]
  script:
    # Пушим проверенный образ в Registry по точному хэшу коммита
    - crane auth login -u "$CI_REGISTRY_USER" -p "$CI_REGISTRY_PASSWORD" "$CI_REGISTRY"
    - crane push image.tar "$IMAGE_TAG"
    # Получаем и сохраняем неизменяемый sha256 digest образа для деплоя в K8s
    - IMAGE_DIGEST=$(crane digest "$IMAGE_TAG")
    - echo "IMMUTABLE_IMAGE=${CI_REGISTRY_IMAGE}@${IMAGE_DIGEST}" > deploy.env
  artifacts:
    reports:
      # Передаем переменную IMMUTABLE_IMAGE в следующие джобы деплоя
      dotenv: deploy.env
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# ------------------------------------------
# 5. ДЕПЛОЙ НА STAGING (Автоматически)
# ------------------------------------------
deploy-to-staging:
  stage: deploy-staging
  image: dtzar/helm-kubectl:3.16
  environment:
    name: staging
    url: https://example.com
  script:
    # Деплоим в Kubernetes через Helm, передавая точный sha256-хэш образа
    - helm upgrade --install my-java-service ./helm-chart
      --namespace staging
      --set image.repository="${IMMUTABLE_IMAGE}"
      --atomic --timeout 5m
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# ------------------------------------------
# 6. ДЕПЛОЙ В PRODUCTION (Continuous Delivery — по кнопке)
# ------------------------------------------
deploy-to-prod:
  stage: deploy-prod
  image: dtzar/helm-kubectl:3.16
  environment:
    name: production
    url: https://example.com
  script:
    # Выкатываем ровно тот же самый образ (по тому же sha256), который проверили на staging
    - helm upgrade --install my-java-service ./helm-chart
      --namespace prod
      --set image.repository="${IMMUTABLE_IMAGE}"
      --atomic --timeout 5m
  # Ключевое отличие Continuous Delivery: этап ждет ручного подтверждения (кнопки Play)
  when: manual
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

---
## Ключевые фишки в этом `.gitlab-ci.yml`, которые стоит озвучить интервьюеру:

1. **Kaniko вместо Docker-in-Docker (DinD) при сборке:** Запуск `docker build` внутри контейнера требует флага `privileged: true`, что является дырой в безопасности раннера. Инструмент **Kaniko** собирает образ в пространстве пользователя без привилегий root.
2. **Shift-Left на уровне образа (`--no-push` + Trivy + `crane`):** Мы сначала собираем образ в локальный файл `image.tar`, проверяем его сканером **Trivy**, и только если критических уязвимостей нет — загружаем в Registry утилитой `crane`. Потенциально уязвимый образ даже не попадает в хранилище.
3. **Иммутабельность через `sha256` digest:** В джобе `push-to-registry` мы вычисляем `crane digest` и передаем строку вида `example.com...` в Helm. Это гарантирует на 100%, что в `staging` и `prod` запустится идентичный набор байтов.
4. **Флаг `--atomic` в Helm:** Если при выкатке в Kubernetes новые поды не пройдут `Readiness Probe` (например, приложение упадет при старте из-за ошибки конфигурации), Helm автоматически откатит релиз на предыдущую рабочую версию за указанный таймаут (`--timeout 5m`).

---
•  [GitLab Runner | GitLab Docs](https://docs.gitlab.com/runner/)
