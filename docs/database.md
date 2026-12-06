# База данных Supabase

Проект: `ekoqeeskifjahoanuptt` (https://ekoqeeskifjahoanuptt.supabase.co).

Схема ниже восстановлена по коду фронтенда, SQL-миграций в репозитории пока нет. Перед изменением схемы сверься с базой: выгрузи её через `npx supabase db dump --schema public` или посмотри в Table Editor. Лучше всего сразу сохранить схему в `supabase/migrations/`, чтобы дальше работать по ней.

## Таблицы

### profiles
Профиль пользователя, id совпадает с `auth.users.id`.

| Поле | Что это |
|---|---|
| `id` | uuid пользователя |
| `name` | имя |
| `avatar` | эмодзи или адрес картинки |
| `color` | цвет в рейтинге и на метках |
| `code` | код для друзей, 6 символов |
| `points` | баллы, считает база |

### places
Метки на карте.

| Поле | Что это |
|---|---|
| `id` | id места |
| `author_id` | кто добавил |
| `title`, `note` | название и описание |
| `category` | ключ из `CATS`: food, coffee, walk, photo, culture, fun, other |
| `lat`, `lng` | координаты |
| `photo_url` | полный адрес фото в Storage |
| `link` | ссылка (сайт места или видео) |
| `source` | откуда видео: tiktok, instagram, youtube, vk; пусто, если место добавлено вручную |
| `created_at` | когда добавлено |

### reactions
Эмодзи-реакции: `place_id`, `user_id`, `emoji`. Ставится через insert, снимается через delete.

### visits
Выполненные задания: `place_id`, `user_id`, `photo_url`, `created_at`.

### friend_requests
Заявки и дружба: `id`, `from_id`, `to_id`, `status` (`pending` или `accepted`). Друзья - это записи со статусом `accepted` в любом направлении.

### plans
Прогулки: `id`, `author_id`, `title`, `starts_at`, `note`, `route` (список точек), `km`, `minutes`, `path` (геометрия маршрута или null).

### plan_members
Приглашённые: `plan_id`, `user_id`, `status` (ответ на приглашение), `updated_at`.

## RPC

| Функция | Аргументы | Что делает |
|---|---|---|
| `send_friend_request` | `p_code` | Заявка по коду друга. Может вернуть `'already'` |
| `respond_friend_request` | `p_id`, `p_accept` | Принять или отклонить заявку |
| `remove_friend` | `p_friend` | Удалить из друзей |
| `admin_users` | пароль администратора | Список пользователей для `admin.html`. Создаётся скриптом `admin.sql`, которого нет в репозитории |

Баллы (`profiles.points`) начисляются на стороне базы, скорее всего триггерами на `places` и `visits`. Значения должны совпадать с `PTS` в `app.js`: место 5, задание 20, автору места за чужое посещение 5. Если меняешь баллы, меняй в обоих местах.

## Storage

Бакет `photos`: фото мест и заданий. В базу пишется полный публичный адрес.

## Edge Functions

Код функций пока хранится только в Supabase. Чтобы с ними работать, их нужно скачать в репозиторий:

```
npx supabase login
npx supabase link --project-ref ekoqeeskifjahoanuptt
npx supabase functions download tg
npx supabase functions download trends
```

После этого функции будут в `supabase/functions/tg/` и `supabase/functions/trends/`.

### tg
Вебхук бота @mestovmeste_bot и API для Mini App. Действия от сайта (POST JSON):

| action | Токен | Ответ |
|---|---|---|
| `auth` (`initData`, `create`) | anon | `{status:'ok', token_hash}` или `{status:'new', name}` |
| `link` (`initData`) | пользователя | привязка Telegram к аккаунту |
| `notify` (`type`: `place`, `friend`, ...) | пользователя | уведомление друзьям в боте |

Также функция принимает ссылки на видео от пользователей бота и создаёт места с `source`.

### trends
POST `{ city, refresh }` → `{ places, updated_at, stale?, busy?, error? }`. ИИ ищет места, которые сейчас популярны в интернете и соцсетях. Результат кэшируется, `busy` значит, что поиск уже идёт.

## Секреты

Хранятся в Supabase (Project Settings → Edge Functions → Secrets), в репозиторий не попадают: токен бота, service role ключ, ключ ИИ-провайдера. Для локальной работы с функциями - файл `supabase/.env`, он должен быть в `.gitignore`.
