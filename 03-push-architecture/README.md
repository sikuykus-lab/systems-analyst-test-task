# Задание 3. Архитектура отправки PUSH-уведомлений

## 1. Постановка

В мобильное приложение «Петрушка Зеленая» нужно отправлять разные типы push-уведомлений:
- транзакционные («заказ слишком долго в корзине», «заказ отменён», «статус доставки изменился»);
- маркетинговые (рассылки, сегментные кампании);
- сервисные (напоминание авторизоваться, новости приложения).

На бэкенде — **микросервисная архитектура**. Нужна верхнеуровневая схема, как именно push-уведомления собираются, обогащаются, фильтруются и доставляются на устройства.

## 2. Принципы решения

| Принцип | Что даёт |
| --- | --- |
| **Асинхронность через брокер сообщений (Kafka)** | Producer-сервисы не блокируются, push-доставка не падает каскадом, ретраи и воспроизведение событий «из коробки». |
| **Единый Notification Service (orchestrator)** | Все правила фильтрации/маршрутизации/локализации в одном месте, а не размазаны по продуктовым сервисам. |
| **Transactional Outbox в producer-сервисах** | Гарантия «бизнес-операция и event опубликован» атомарно, без двухфазного коммита. |
| **Шаблоны и локализация в отдельном сервисе** | Маркетологи правят тексты без релиза. |
| **User Preferences отдельным сервисом** | Соблюдаем opt-out, DND, тихие часы — централизованно и аудируемо. |
| **DLQ + ретраи с экспоненциальным backoff** | Падения FCM/APNs не теряют сообщения. |
| **Обратная связь от устройства в analytics-loop** | Метрики доставки/открытия → продуктовые отчёты, оптимизация частоты. |

## 3. Архитектурная схема (компоненты)

```mermaid
flowchart LR
    subgraph Producers[Бизнес-сервисы - Producers]
        Cart[cart-service]
        Order[order-service]
        Mkt[marketing-service]
        Other[...прочие сервисы]
    end

    Cart -- outbox --> Bus[(Kafka<br/>topic: notifications.events)]
    Order -- outbox --> Bus
    Mkt -- outbox --> Bus
    Other -- outbox --> Bus

    Bus --> Orch[Notification Orchestrator]

    Orch <--> Prefs[(User Preferences<br/>service)]
    Orch <--> Tpl[(Template Service<br/>i18n + A/B)]
    Orch <--> Tokens[(Device Token Registry<br/>FCM/APNs tokens)]
    Orch -- failed --> DLQ[(Kafka DLQ)]

    Orch --> Gateway[Push Gateway]
    Gateway --> FCM[(FCM<br/>Google)]
    Gateway --> APNs[(APNs<br/>Apple)]
    Gateway --> WebPush[(Web Push)]

    FCM --> AppA[Android app]
    APNs --> AppI[iOS app]
    WebPush --> WebApp[Web app]

    AppA -- delivery/open --> Analytics[(Analytics Service)]
    AppI -- delivery/open --> Analytics
    WebApp -- delivery/open --> Analytics

    Admin[Admin / Marketing UI] --> Mkt
    Admin --> Tpl
```

### 3.1. Назначение компонентов

| Компонент | Зона ответственности |
| --- | --- |
| **Producer-сервисы** (cart, order, marketing, …) | Эмиссия доменных событий, требующих уведомления. Используют **Transactional Outbox**: запись в БД + строка в `outbox` в одной транзакции; отдельный relay-процесс публикует в Kafka. |
| **Kafka** (`notifications.events`) | Шина событий между producer-ами и orchestrator-ом. Партиционирование по `userId` для упорядоченности per-user. |
| **Notification Orchestrator** | Центральный consumer. Применяет правила: проверяет preferences, выбирает шаблон, локализует payload, забирает токены устройств, вызывает Push Gateway. Дедупликация по `eventId`. |
| **User Preferences Service** | Хранит настройки пользователя: каналы (push/email/SMS), категории (transactional / marketing / system), DND-окно, общий opt-out. |
| **Template Service** | Хранит шаблоны (`templateId` → текст с плейсхолдерами), поддерживает локализацию и версионирование, A/B-варианты. |
| **Device Token Registry** | Маппинг `userId` → список `(platform, token, lastSeen, locale)`. Подписка/отписка устройств; чистка протухших токенов. |
| **Push Gateway** | Тонкая абстракция над FCM/APNs/WebPush: батчинг, ретраи, обработка ошибок провайдера, отзыв «битых» токенов в Token Registry. |
| **DLQ** | Сообщения, не обработанные после N попыток; ручной разбор + alerting. |
| **Analytics Service** | Принимает события `push_delivered`, `push_opened`, `push_dismissed`. Отчёты по конверсии/частоте. |
| **Admin / Marketing UI** | Сборка и запуск кампаний (попадают в `marketing-service`), редактирование шаблонов в `template-service`. |

## 4. Sequence: «Забытая корзина → push»

```mermaid
sequenceDiagram
    autonumber
    participant U as User (mobile)
    participant CART as cart-service
    participant DB as cart DB + outbox
    participant K as Kafka<br/>notifications.events
    participant ORCH as Notification Orchestrator
    participant PRF as User Preferences
    participant TPL as Template Service
    participant TOK as Device Token Registry
    participant GW as Push Gateway
    participant FCM as FCM/APNs
    participant ANL as Analytics

    U->>CART: добавил товар, ушёл из приложения
    CART->>DB: UPDATE cart + INSERT outbox(eventType=cart.idle)
    Note over CART,DB: одна транзакция (Transactional Outbox)
    DB-->>K: relay публикует событие cart.idle (через 30 минут)
    K->>ORCH: consume(cart.idle, userId, cartId)
    ORCH->>PRF: канал push разрешён? категория marketing разрешена? DND?
    PRF-->>ORCH: разрешено
    ORCH->>TPL: render(template=cart.idle, locale=ru-RU, vars)
    TPL-->>ORCH: payload {title, body, data}
    ORCH->>TOK: getActiveTokens(userId)
    TOK-->>ORCH: [iosToken, androidToken]
    ORCH->>GW: send(payload, tokens)
    GW->>FCM: HTTP/2 push
    FCM-->>U: системное уведомление
    U-->>FCM: открыл push
    FCM-->>ANL: push_opened
    ORCH-->>ANL: push_sent (с requestId, eventId)
```

## 5. Ключевые решения и обоснования

### 5.1. Почему Kafka, а не sync-вызовы из бизнес-сервиса
- **Развязка**: cart-service не знает про FCM/APNs.
- **Надёжность**: пик нагрузки (массовая рассылка) не валит cart-service.
- **Ретраи и replay**: можно перепроиграть события за период, если, например, упал Push Gateway.
- **Аудит**: все события «прошли» через брокер — единая точка для трейсинга.

### 5.2. Почему Outbox pattern, а не прямая публикация в Kafka из кода сервиса
- Без outbox: после `commit()` в БД приложение может упасть до публикации события → событие потеряно.
- С outbox: запись в `outbox` происходит **в той же транзакции**, что и бизнес-операция, значит атомарно. Отдельный relay читает `outbox` и публикует в Kafka **at-least-once**; на стороне consumer-а — идемпотентность по `eventId`.

### 5.3. Где и как применяются User Preferences
- Orchestrator делает **синхронный** вызов в Preferences Service до построения payload — чтобы не тратить ресурсы на render и токены, если пользователь отключил уведомления.
- Preferences кешируется (ttl 1–5 мин) внутри orchestrator-а, инвалидация — событием `user.preferences.changed`.

### 5.4. Локализация и шаблоны
- Шаблон идентифицируется `templateId` (например, `cart.idle.v2`), хранит набор локалей + вариант A/B.
- Подстановка переменных — на стороне Template Service (а не producer-а), чтобы маркетинг мог менять формулировки без релиза.

### 5.5. Управление токенами
- Каждое устройство при логине регистрирует токен через `POST /devices`. Запись содержит `platform`, `token`, `appVersion`, `locale`, `lastSeen`.
- Push Gateway при получении ошибок `NotRegistered`, `InvalidRegistration` от FCM/APNs **сразу** инвалидирует токен в Token Registry.
- Периодическая чистка токенов с `lastSeen > 90 дней`.

### 5.6. Идемпотентность и дедупликация
- Каждое событие в Kafka имеет уникальный `eventId` (UUID, генерится producer-ом).
- Orchestrator хранит short-term cache отправленных `eventId` (Redis, TTL 24 часа) — повторная доставка из Kafka не приведёт к повторному push-у.

### 5.7. DLQ и ретраи
- В Push Gateway: ретраи с экспоненциальным backoff (1с → 5с → 30с → 5мин). После 5 неудач — событие в DLQ.
- DLQ мониторится; алерт на превышение порога. Ручной разбор + возможность перепроиграть.

### 5.8. Throttling и rate-limit
- Per-user rate-limit (например, не более 3 marketing-push в сутки) проверяется в Notification Orchestrator против Preferences/историю отправок.
- Per-platform лимиты (например, FCM 1000 RPS на проект) учитываются в Push Gateway.

### 5.9. Тихие часы / DND
- Преференса `dnd: { from: "22:00", to: "08:00", tz: "Europe/Moscow" }`.
- Транзакционные события (`order.cancelled`, `order.delivery_status`) имеют флаг `bypassDnd=true` и доставляются всегда; маркетинговые — откладываются до конца окна или отменяются (по политике).

### 5.10. Безопасность
- Внутренние сервисы общаются через mTLS / service mesh.
- Регистрация токенов — только с валидным access-token пользователя.
- Логи не содержат тел уведомлений (PII).

## 6. Что осознанно вынесено за скобки

- Конкретный выбор брокера (RabbitMQ был бы тоже допустим, но для аналитики/replay Kafka удобнее).
- In-app уведомления (notification center внутри приложения) — отдельный read-side, может слушать тот же топик.
- Email/SMS-каналы — реализуются как ещё один gateway за orchestrator-ом, схема симметрична.
- Конкретная схема БД сервисов и протокол REST/gRPC между ними.

## 7. Что обсуждаем на собеседовании

- Альтернатива: **Kafka vs RabbitMQ** для этой задачи (порядок, retention, replay).
- **Outbox** vs Change Data Capture (Debezium) — когда что выбираем.
- Где идемпотентность: producer / broker / consumer — почему именно у consumer-а.
- Согласование DND и транзакционных уведомлений — кто решает «обходить или нет».
- Монолит-альтернатива: насколько эта схема избыточна, если у нас ~100k DAU.
