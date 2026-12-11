# AGENTS.md — «ТиДи Ассистент»

Мобильный Flutter-клиент к бэкенду AI-агентов (master + агенты).
Состояние — Riverpod. Кодогенерации нет: DTO и copyWith пишутся руками.

Перед работой прочитай README.md и этот файл. README может отставать —
источник правды код и этот файл.
Если в задаче не указана платформа (Android / Aurora OS) — по умолчанию Android
(для этого проекта это перекрывает глобальное «уточняй платформу»).

## Платформы

- Основные: Android и Aurora OS. iOS/macOS/Windows/Linux/Web — не цель.
- Платформенный код Aurora лежит в `aurora/` (CMakeLists.txt, RPM spec, .desktop).
- Любой новый плагин с нативным кодом сначала проверяем на поддержку Aurora.
  Прецедент: `file_picker` подключён форком с hub.mos.ru — не заменять на pub.dev
  без проверки Aurora.
- Версии SDK и зависимости не менять без согласования.
- Redirect URI одинаков для dev и prod: `ru.tidi.assistant:/oauth2redirect`.
  На Android-эмуляторе меняется только API base (`10.0.2.2` вместо IP),
  redirect не меняется.

## Архитектура и границы слоёв

Целевое направление зависимостей:

    screens/widgets → providers → domain → data → core

Правила:

> Полный текст README бэкендера — в `readme-backend-full.md`,
> но это архив: читать только после моего явного разрешения, править нельзя

- `core` не знает про домен и UI.
- `data` — API, DTO, мапперы, репозитории. Бизнес-логики здесь нет.
- `domain` — модели, сервисы, use-case. **Не импортирует `data/models` (DTO)
  и `data/datasources`**. Зависимость от `data/repositories` — известный долг,
  не тиражировать. Сейчас `data/repositories` тянут 7 файлов:
  `chat_history_loader`, `chat_sources_fetcher`, `send_message_usecase`,
  `start_rag_chat_usecase`, `create_rag_usecase`, `upload_attachment_usecase`,
  `watch_rag_readiness_usecase`; DTO тянут `send_message_usecase` и
  `chat_stream_handler` (всего 8 файлов). Новый код — только через доменные
  типы.
- `providers` — состояние и DI. HTTP-вызовов в провайдерах нет.
- `screens/widgets` не знают про DTO и не ходят в сеть.
- Новый сценарий = use-case в `domain/usecases/` + провайдер + экран.
- Регистрация API/репозиториев и базовых провайдеров — в
  `providers/agent_provider.dart`; провайдеры состояния (`sessionProvider`,
  `chatProvider`, `chatListProvider`, `ragListProvider`) — в своих файлах.

## Состояние

- `sessionProvider` — единственный источник правды о сессии
  (`agentId`, `sessionId`, `ragId`, `agentDisplayName`).
  Не дублировать эти поля в `ChatState` и других состояниях.
- Активный стрим живёт в `chatProvider`. Отмены стрима пока нет — это известный
  баг: при `loadChat` во время генерации дельты могут попасть в новый чат.
- Списки (`chatListProvider`, `ragListProvider`) — кэш в памяти,
  инвалидируются вручную. Оффлайн-кэша нет и не добавлять без задачи.

## Сеть и SSE

- Все запросы — только через `AppHttpClient` из `httpClientProvider`.
  Не создавать `AppHttpClient()` и `http.Client()` напрямую.
- Все запросы идут через master (`/api/`); порты агентов (8001/8002/...)
  не использовать.
- Заголовки собираются в одном месте (`_mergeHeaders` в `http_client.dart`).
  Авторизация, `X-User-Id` и прочие общие заголовки — только там.
- `postMultipart` **не бросает** на статусах >= 400: ошибки разбирает вызывающий.
  Не забывать про это при правках загрузки файлов.
- SSE: `EventSource` не использовать (не умеет `Authorization`).
  Формат — OpenAI Responses API, есть heartbeat `: ping`.
  Watchdog бездействия — 60 с (`withInactivityTimeout`), heartbeat его сбрасывает.
- `response.completed` приходит в двух форматах (вложенный OpenAI и «плоский»
  у `agentic_rag`). Оба обязаны поддерживаться.
- Таймауты и лимиты — только из `AppConfig`, не хардкодить в слоях.

## Ошибки

- Иерархия `AppException`: сетевые, серверные, файловые, RAG, бизнесовые.
  Новый тип ошибки — новый класс в `core/errors/`, а не `Exception('...')`.
- Наружу (в UI) отдаём `userMessage` через `ErrorHandler`; технические детали — в лог.
- HTTP-статусы классифицируются в репозиториях по смыслу
  (`404` списка ≠ `404` сообщения, `409` — лимит RAG, `413/415/502` — файлы).
- Тело ошибки master — `{"error": {"message", "type", "param", "code"}}`;
  в UI отдаём `message`, а не только статус.
- В логи не попадают токены, пароли, `code`, `code_verifier`, тела auth-запросов.

## Авторизация (OIDC, Keycloak) — действующий контракт

> Master уже требует JWT: запросы без `Authorization: Bearer` не работают,
> старые версии приложения не поддерживаются. Обратной совместимости
> с `X-User-Id` нет. Раздел обязателен к реализации; сейчас в коде только
> временный `X-User-Id`, OIDC-авторизации нет.

**Контракт текущего контура (HTTP, белый IP, без домена):**

- authority: `http://<IP>:8005/auth/realms/tidi`;
- client_id: `master-node`;
- scope: `openid profile email`;
- redirect_uri: `ru.tidi.assistant:/oauth2redirect` (одна косая черта, без хоста;
  одинаков для dev и prod);
- API base: `http://<IP>:8005/api` (только через master/nginx).

**Поток и токены:**

- Только Authorization Code + PKCE (S256). Пароль вводится на стороне Keycloak,
  в приложении формы логина и пароля нет.
- Client `master-node` публичный: **никакого client secret в коде и assets**.
- Токены — только в защищённом хранилище платформы. `SharedPreferences`,
  файлы, `.env` — запрещены.
- access ~12 ч; refresh — пока жива SSO-сессия Keycloak (idle 30 мин,
  max 10 ч). Не хардкодить: реагировать на `401`.
- Refresh — single-flight; ротацию refresh-токена поддерживать.
- `401` → один refresh и один повтор. Больше одного раза нельзя.
  Если refresh не удался — logout и повторный логин.
- `403` → refresh не делать, показать «Нет доступа».
- Пока access-токен валиден — не разлогинивать из-за неудачного refresh по сети.
- `Authorization: Bearer <access>`; `X-User-Id` — legacy, после внедрения JWT
  не отправлять. `sub` из токена — это `user_id`.
- Роли: `platform-user` выдаётся автоматически, `platform-admin` — вручную.
  `realm_access.roles` — только для UI. Подпись JWT проверяет master.

**Регистрация:**

- Отдельного экрана нет: открывать hosted-страницу
  `/protocol/openid-connect/registrations` с теми же PKCE-параметрами.
- `verifyEmail=false` (подтверждено бэкендом): после регистрации сразу
  приходит `code`; ветку «подтвердите почту» не реализовывать.

**Logout:**

- RP-initiated: `id_token_hint` обязателен. `post_logout_redirect_uri`
  передавать только если URI зарегистрирован.
- **Блокер:** в `post.logout.redirect.uris` сейчас только web-localhost
  (`http://localhost:3000/*`, `http://127.0.0.1:3000/*`), мобильной схемы нет.
  Пока бэкенд не добавит `ru.tidi.assistant:/oauth2redirect`, мобильный logout
  делать без redirect: очистить токены и закрыть browser session.

## Конфиг и секреты

- URL, authority, client_id, scope, redirect_uri, лимиты, таймауты, ID агентов —
  только в `core/config/app_config.dart`.
- `.env` попадает в assets: секретов там быть не может. `USER_ID` — временный,
  удалить после внедрения JWT.
- `client_id`, `authority`, `scope`, `redirect_uri` — не секреты, но менять их
  без согласования с бэкендом нельзя.
- Текущий контур — HTTP (TLS не будет, подтверждено бэкендом). Cleartext
  разрешён только для известного хоста/IP бэкенда; `base-config` не открывать
  для всех доменов. Это принятый риск: пароли и токены в транзите не защищены.
  При появлении TLS — HTTPS + `usesCleartextTraffic=false`.
- `allowBackup` — выключить либо исключить secure storage из бэкапа.
- Не менять публичные контракты API по своему усмотрению: формат запросов,
  имена полей, `model: "rag/<uuid>"` — согласовывать.

## UI

- Язык интерфейса — русский, строки пока хардкодятся в виджетах (ARB нет).
- Навигация — `Navigator`, без go_router.
- Стили и цвета — только из `theme/app_theme.dart`.
- Ошибки чата и ошибки вложений — разные сущности, показывать раздельно.
- Новый экран — `ConsumerWidget`/`ConsumerStatefulWidget`, без ручного `setState`
  для бизнес-состояния.

## RAG и вложения

- Создание набора: `rag_ingestion` (доступен с ролью `platform-user`);
  диалог: `agentic_rag` + `model: rag/<id>`.
- Загрузка RAG-файлов неатомарна: при частичной ошибке перечитывать список
  документов, а не предполагать «всё или ничего».
- `document_chat` (вложения): до 25 МБ, до 5 файлов, MinerU синхронный,
  таймаут 10 минут. RAG: до 200 МБ/файл, пачки по 10, до 20 ГБ/набор.
- Файл без `remoteId` в запрос не попадает.

## Aurora OS

- Любая фича, завязанная на натив (deep links, secure storage, браузер),
  считается незавершённой без проверки на Aurora.
- Кастомная схема `ru.tidi.assistant` обязательна для возврата с Keycloak.
  В `aurora/desktop/ru.tidi.assistant.desktop` нужен
  `MimeType=x-scheme-handler/ru.tidi.assistant`; сейчас его нет — логин на
  Aurora не работает. Это блокер, а не «проверить потом».
- Если платформа чего-то не умеет — не подменять защищённое хранилище обычным
  файлом. Сначала согласовать fallback.

## Проверки и процесс

- `flutter analyze` и `flutter test` запускать по просьбе, не автоматически.
- Перед PR: сборка под целевую платформу и ручной прогон затронутого сценария.
- Не коммитить, не пушить, не удалять файлы без явной просьбы.
- Правки за пределами названных файлов — сначала список и согласование;
  глобальное правило «задача >1 файла → сначала план» действует.
- Не «улучшать» попутно чужой код: рефакторинг — отдельной задачей.