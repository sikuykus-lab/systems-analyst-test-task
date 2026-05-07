# Задание 2. Проектирование REST API «Магазины партнёров»

## 1. Контекст

Мобильное приложение «Петрушка Зеленая» открывает экран **«Магазины партнёров»**: пользователь видит список плашек партнёрских магазинов; при тапе на плашку открывается **внешний** ресурс (сайт партнёра).

Задача — спроектировать REST API, который данные для этого экрана отдаёт.

## 2. Эндпоинт

```
GET /api/v1/partner-stores
```

### Обоснования

| Решение | Почему |
| --- | --- |
| `GET` | Чтение списка, идемпотентно, кешируется. |
| `/api/v1/` | Версионирование через URI — простая эволюция контракта. |
| `partner-stores` (kebab-case) | Коллекционный ресурс, множественное число — стандартная практика REST. |
| Пагинация в query | Большие списки партнёров → страничный вывод; экран использует pull-to-refresh + бесконечную ленту. |

### Параметры запроса

| Параметр | Тип | Обязательный | По умолчанию | Описание |
| --- | --- | --- | --- | --- |
| `page` | integer ≥ 1 | нет | `1` | Номер страницы. |
| `limit` | integer 1..50 | нет | `20` | Размер страницы. |
| `category` | string | нет | — | Фильтр по категории (`groceries`, `electronics`, `pharmacy`, …). |
| `search` | string | нет | — | Поиск по названию партнёра. |
| `lat`, `lon` | float | нет | — | Геолокация для сортировки «ближе → дальше», если применимо. |

### Заголовки

| Заголовок | Назначение |
| --- | --- |
| `Authorization: Bearer <token>` | Опционально. Если пользователь авторизован — учитываются персональные баннеры/таргетинг. Экран доступен и гостю. |
| `Accept-Language: ru-RU, en;q=0.5` | Локаль — для названий, описаний, креативов. |
| `X-Client-Version: 4.7.0 (ios)` | Версия и платформа клиента — для совместимости и аналитики. |
| `X-Request-Id: <uuid>` | Сквозной id запроса для трейсинга. |

## 3. Пример запроса

```http
GET /api/v1/partner-stores?page=1&limit=20 HTTP/1.1
Host: api.petrushka.ru
Accept: application/json
Accept-Language: ru-RU
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
X-Client-Version: 4.7.0 (ios)
X-Request-Id: 8e1b9c5e-3d7b-4c39-8d2c-1a1d2b9b1f10
```

```bash
curl --request GET \
  --url 'https://api.petrushka.ru/api/v1/partner-stores?page=1&limit=20' \
  --header 'Accept: application/json' \
  --header 'Accept-Language: ru-RU' \
  --header 'Authorization: Bearer <ACCESS_TOKEN>' \
  --header 'X-Client-Version: 4.7.0 (ios)' \
  --header 'X-Request-Id: 8e1b9c5e-3d7b-4c39-8d2c-1a1d2b9b1f10'
```

См. также готовый файл [`request.http`](request.http) — открывается в IntelliJ HTTP Client / VS Code REST Client.

## 4. Пример ответа

`200 OK`, `Content-Type: application/json; charset=utf-8`

```json
{
  "data": [
    {
      "id": "store_001",
      "name": "ВкусВилл",
      "logoUrl": "https://cdn.petrushka.ru/partners/vkusvill/logo@3x.png",
      "description": "Натуральные продукты с доставкой за час",
      "category": "groceries",
      "externalUrl": "https://vkusvill.ru/?utm_source=petrushka&utm_medium=app&utm_campaign=partner_screen",
      "isSponsored": true,
      "badgeText": "Доставка за час",
      "analyticsTag": "partner_vkusvill",
      "displayOrder": 1
    },
    {
      "id": "store_002",
      "name": "Аптека 36.6",
      "logoUrl": "https://cdn.petrushka.ru/partners/apteka366/logo@3x.png",
      "description": "Лекарства и товары для здоровья",
      "category": "pharmacy",
      "externalUrl": "https://366.ru/?utm_source=petrushka",
      "isSponsored": false,
      "badgeText": null,
      "analyticsTag": "partner_apteka366",
      "displayOrder": 2
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 42,
    "hasNext": true
  },
  "meta": {
    "requestId": "8e1b9c5e-3d7b-4c39-8d2c-1a1d2b9b1f10",
    "generatedAt": "2026-05-07T17:55:12Z"
  }
}
```

Полный пример — [`response.example.json`](response.example.json).

### Описание полей карточки магазина

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `id` | string | да | Стабильный идентификатор партнёра, для аналитики и кеша. |
| `name` | string | да | Название магазина, отображается на плашке. |
| `logoUrl` | string (URL) | да | Лого для плашки. CDN, поддерживает HTTPS, retina-ассеты. |
| `description` | string | нет | Короткий слоган (≤ 80 символов). |
| `category` | string (enum) | да | Категория партнёра — для фильтра и сортировки. |
| `externalUrl` | string (URL) | **да** | URL для перехода по тапу на плашку. Открывается в системном браузере / WebView (по продуктовому решению). Может содержать UTM-метки. |
| `isSponsored` | boolean | да | Маркировка «реклама/спонсорство» — закон о рекламе требует пометку. |
| `badgeText` | string\|null | нет | Бейдж рядом с плашкой (например, «Доставка за час»). |
| `analyticsTag` | string | да | Тег для логирования событий `partner_screen_tile_shown` / `_click`. |
| `displayOrder` | integer | да | Порядок сортировки на экране (приходит с сервера, клиент не сортирует). |

## 5. Ошибки

Единый формат:

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Параметр limit должен быть в диапазоне 1..50",
    "field": "limit"
  },
  "meta": {
    "requestId": "8e1b9c5e-3d7b-4c39-8d2c-1a1d2b9b1f10"
  }
}
```

| HTTP | code | Когда |
| --- | --- | --- |
| `400` | `INVALID_REQUEST` | Невалидные параметры (`page`, `limit`, `category`). |
| `401` | `UNAUTHORIZED` | Если эндпоинт стал авторизованным и токен невалиден. |
| `429` | `RATE_LIMITED` | Превышен rate-limit. Заголовок `Retry-After`. |
| `500` | `INTERNAL_ERROR` | Сбой бэкенда. Клиент показывает retry-плашку. |

## 6. Поведение клиента (как использовать ответ)

1. Клиент рендерит плашки в порядке `displayOrder`.
2. На рендере плашки эмитится `partner_screen_tile_shown` с `analyticsTag`.
3. По тапу на плашку — `partner_screen_tile_click` (с `analyticsTag` и `position`), затем открытие `externalUrl`:
   - iOS: `SFSafariViewController` (рекомендовано) или `Linking.openURL`;
   - Android: `Custom Tabs` или `Intent.ACTION_VIEW`.
4. UTM-метки уже в `externalUrl` — клиент **не модифицирует** URL.
5. Если `isSponsored = true` — на плашке отображается пометка «Реклама».

## 7. Кеширование и производительность

- Клиент кеширует ответ на ~5 минут (in-memory) — список партнёров не меняется ежесекундно.
- На сервере допустим CDN-кеш с тегами по `category` / `Accept-Language`; инвалидация — событием из админки партнёров.
- Заголовки `Cache-Control: public, max-age=300, stale-while-revalidate=60`, `ETag`.

## 8. Что осознанно вынесено за скобки

- Аутентификация — отдельный домен (Auth API), здесь только `Bearer`-проброс.
- Детальная страница партнёра (`GET /partner-stores/{id}`) — отдельный эндпоинт по аналогии.
- Серверная аналитика клика (`POST /partner-stores/{id}/click`) — добавляется, если нужна серверная атрибуция помимо клиентской.
