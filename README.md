# Feature Toggle PoC

Четыре отдельных компонента: **Camel Registry**, **Java Client Library**, **Demo Spring Boot Service**, **Nuxt 4 UI**. Контракт: `OFF / COHORT / ON`, когорта через глобальную роль `early_access`, без `scope_depts` в MVP.

Режимы запуска, подключение существующего realm и работа с внешними ролями описаны в [руководстве по SSO](Feature-Toggle-backend/docs/KEYCLOAK.md#как-переключить-режим).

## Локальная проверка без Keycloak

Для Registry и Shipping Quote задайте `FEATURE_TOGGLE_SSO_ENABLED=false`, для Nuxt — `NUXT_PUBLIC_SSO_ENABLED=false`. В этом режиме HTTP API работают без токена. Запускайте их на loopback и используйте тестовые данные. При обычном запуске SSO включён. [Команды запуска и проверка пилота](Feature-Toggle-backend/docs/KEYCLOAK.md#локальный-режим-без-keycloak)

## Запуск

Требуются Docker Engine с Compose v2 и доступ к Docker Hub/Maven Central/npm registry при первой сборке.

```bash
docker compose up -d --build
```

Открыть:

| Компонент | URL |
|---|---|
| Nuxt UI | http://localhost:3000 |
| Registry Swagger UI | http://localhost:8170/swagger-ui/index.html |
| Registry OpenAPI YAML | http://localhost:8170/openapi.yaml |
| Registry REST | http://localhost:8170/api/v1/features |
| Demo Swagger UI | http://localhost:8171/swagger-ui/index.html |
| Demo evaluation | http://localhost:8171/api/demo/evaluate?feature=policy.new-editor&earlyAccess=true |
| Shipping Quote App Swagger UI | http://localhost:8172/swagger-ui/index.html |
| PostgreSQL 17 (host) | localhost:5433, `feature/feature`, база `feature_flags` |
| Redis 7 (host) | localhost:6379 |

Запуск smoke-теста:

```bash
python3 scripts/smoke.py
```

Остановка: `docker compose down`. Полная очистка данных, включая Postgres и Redis: `docker compose down -v`.

## Модули

```text
registry/      Spring Boot + Camel YAML DSL, REST + SQL + Redis
client/        Java 21 library, Spring Boot auto-configuration, StringRedisTemplate
demo/         Spring Boot REST API для проверки client.getState(...)
frontend/      Nuxt 4, административный UI и проверка флагов
compose.yaml   PostgreSQL 17 + Redis 7.4 + 3 приложения
```

Registry не содержит Java Controller, Repository, Service для CRUD. Все вызовы PostgreSQL и Redis и HTTP маршрутизируются через `registry/src/main/resources/camel/feature-registry.camel.yaml`. Единственный вспомогательный Java-конфиг Registry задаёт StringRedisSerializer, чтобы Camel и независимая Java-библиотека использовали один Redis-протокол (`HGET ft:states <feature-key>`).

Gradle (если локально установлен Gradle 8.14.x и Java 21):

```bash
gradle :client:test :registry:bootJar :demo:bootJar
```

Для локального запуска без Compose нужно самостоятельно поднять PostgreSQL, выполнить `docker/postgres/001_schema.sql`, запустить Redis, затем `gradle :registry:bootRun` и `gradle :demo:bootRun`. По умолчанию каждый сервис ожидает порт 8080 — при одновременном локальном запуске задайте `SERVER_PORT=8081` Registry и `SERVER_PORT=8082` Demo. UI: `cd frontend && npm install && NUXT_REGISTRY_URL=http://localhost:8081 NUXT_DEMO_URL=http://localhost:8082 npm run dev`.

## Работа флагов

| Registry state | user with early_access | normal user | no user context |
|---|---|---|---|
| OFF | false | false | false |
| COHORT | true | false | false |
| ON | true | true | true |

`getState(featureKey, UserContext)` возвращает только `boolean`; бизнес-права проверяются отдельно сервисом. Если Redis недоступен или флаг отсутствует, PoC возвращает `false` (fail-closed to legacy). В Demo роли берутся из query-параметров **только для тестирования**.

### REST примеры

```bash
# Список
curl -s http://localhost:8170/api/v1/features

# Создать
curl -i -X POST http://localhost:8170/api/v1/features \
  -H 'Content-Type: application/json' \
  -d '{"key":"policy.new-view","description":"Новый просмотр полиса","state":"COHORT"}'

# Изменить
curl -i -X PUT http://localhost:8170/api/v1/features/policy.new-view \
  -H 'Content-Type: application/json' \
  -d '{"description":"Новый просмотр полиса","state":"ON"}'

# Проверить клиентскую библиотеку через отдельный Demo Service
curl -s 'http://localhost:8171/api/demo/evaluate?feature=policy.new-view&earlyAccess=true'

# История
curl -s http://localhost:8170/api/v1/features/policy.new-view/history

# Архивировать: в Redis запишется OFF
curl -i -X DELETE http://localhost:8170/api/v1/features/policy.new-view

----------------------------
# Примеры для Shipment Quote App представлены для отключенного keycloak и эмуляции наличия/отсутвия роль early-access в пользовательском контексте.

# Проверка работы Shipment Quote App, отработает новая функциональность под feature toogle
curl -X 'POST' \
  'http://127.0.0.1:8172/api/quotes?earlyAccess=true' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{"zone":"CITY","weightGrams":1500}'

# Проверка работы Shipment Quote App, отработает старая функциональность под feature toogle
curl -X 'POST' \
  'http://127.0.0.1:8172/api/quotes?earlyAccess=false' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{"zone":"CITY","weightGrams":1500}'
```

## Redis и согласованность

- Ключ `ft:states` — Redis hash, поле — идентификатор feature, значение — `OFF/COHORT/ON` (обычные UTF-8 строки).
- Camel публикует `HSET` непосредственно после SQL INSERT/UPDATE/soft DELETE.
- Отдельный Camel timer каждые 5 секунд сверяет SQL-состояния с Redis. Архивные записи остаются `OFF`.
- Не используется второй L1-кэш в JVM; клиент выполняет один Redis HGET при каждом вызове. Невозможность прочитать Redis → `false`.
- **PoC не обеспечивает атомарность между PostgreSQL и Redis.** Если Redis падает после commit в PostgreSQL, HTTP операция может вернуть ошибку, хотя запись уже сохранена; состояние восстановится после запуска reconciler. При одновременных изменениях возможна гонка порядка HSET. Для production требуется transactional outbox + строго упорядоченное применение версии флага в Redis.
- Это не гарантированный мгновенный kill switch: время распространения нужно измерить в среде эксплуатации; fallback при недоступном Redis — OFF.

## Границы PoC и развитие

- `scope_depts` предусмотрен в PostgreSQL как nullable `TEXT[]`, **не возвращается через API, не используется при вычислении флага**, и не редактируется UI. Он зарезервирован как основа будущего решения; его семантика и связь с IAM пока не определены.
- Когорта пока глобальная роль `early_access`, не per-feature enrollment. Все флаги COHORT доступны носителю этой роли при наличии базовых бизнес-прав.
- Только безопасно переключаемая функциональность. Не использовать для невоспроизводимых расчётов, проводок или Temporal workflow branching без фиксации выбранной ветки.
- Не включены authentication/authorization управляющего API, audit actor из IAM, optimistic locking для конкурентных изменений, alerting, согласование изменений, зафиксированный SLA kill switch, multi-instance coordination.
- Архивирование в MVP необратимо через API: повторное создание того же ключа возвращает 409.
- В PoC используется технический SQL trigger для audit history. Любой CRUD и доступ к Redis выполняет Camel YAML; Java-код Registry для CRUD отсутствует.
- API документирован вручную в `openapi.yaml`, Swagger UI показывает этот контракт; не является автоматически сгенерированной схемой маршрутов.

## Проверка проекта

```bash
python3 scripts/verify_static.py  # pip install pyyaml
python3 scripts/smoke.py          # после docker compose up
```

Документ с обоснованием архитектуры и рисками — `docs/ARCHITECTURE.md`.
