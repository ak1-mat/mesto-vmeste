# Архитектура

```
Браузер / Telegram Mini App
  index.html + *.js (GitHub Pages)
      │  supabase-js (anon-ключ + сессия пользователя)
      ▼
Supabase (облако, проект ekoqeeskifjahoanuptt)
  Postgres + RLS   таблицы, RPC, триггеры начисления баллов
  Auth             сессии пользователей
  Storage          бакет photos
  Edge Functions   tg (бот и вход через Telegram), trends (ИИ-поиск мест)
      │
      ├── Telegram Bot API (@mestovmeste_bot)
      └── ИИ-провайдер (ключ в секретах функции trends)

Карта: 2ГИС MapGL (ключ в config.js), запасной вариант Leaflet + OpenStreetMap
```

## Глобальное состояние

`app.js` держит всё в объекте `S`:

- `S.user` - пользователь Supabase Auth
- `S.me` - его строка из `profiles`
- `S.profiles` - Map профилей по id (сам пользователь, друзья, участники прогулок)
- `S.friends`, `S.incoming`, `S.outgoing` - друзья и заявки
- `S.places`, `S.reactions`, `S.visits` - места и всё, что к ним относится
- `S.plans`, `S.planMembers` - прогулки

`loadAll()` загружает всё заново, `refresh()` вызывает `loadAll()` и `renderAll()`. После любой записи в базу код зовёт `refresh(false)`. Это просто, но при росте данных станет медленно, тогда понадобится частичное обновление.

Константы в начале `app.js`: `CATS` (категории мест), `PTS` (баллы: place 5, visit 20, visited 5), `OTP_LEN`. `SRC` (соцсети для видео) объявлен ниже, около функции `videoEmbed`.

## Сценарии

### Вход через Telegram

1. Бот по «Старт» создаёт аккаунт (Edge Function `tg`).
2. Mini App открывается с `tgWebAppData` в адресе. `tg.js` подгружает `telegram-web-app.js` только в этом случае.
3. `TG.boot()` отправляет в `tg` запрос `{ action: 'auth', initData, create }`.
4. Функция проверяет подпись initData, находит пользователя и возвращает `{ status: 'ok', token_hash }`.
5. Сайт вызывает `sb.auth.verifyOtp({ token_hash, type: 'email' })` (если не вышло, `type: 'magiclink'`) и получает обычную сессию Supabase.
6. Если пользователь новый, приходит `{ status: 'new', name }` и сайт показывает экран регистрации.

Если человек сам вышел, в sessionStorage ставится `mv_tg_out`, и автоматического входа не будет.

`{ action: 'link' }` привязывает Telegram к уже существующему аккаунту. `{ action: 'notify', type, ... }` с токеном пользователя отправляет друзьям уведомление в бота (`place` - новое место, `friend` - заявка в друзья).

### Добавление места

Пользователь тыкает в карту, заполняет форму. Фото сжимается в `compress()` (до 1600 px, JPEG 0.85) и грузится в Storage `photos` через `uploadPhoto()`. Затем `insert` в `places`, после чего `TG.notify('place')`.

### Место из видео

Ссылку на видео присылают боту, обрабатывает Edge Function `tg`: ИИ определяет место и создаёт строку в `places` с полями `source` (`tiktok`, `instagram`, `youtube`, `vk`) и `link`. Фронтенд по `source` показывает значок 🎬 и встраивает плеер (`videoEmbed()` в `app.js`).

### Задание

Чужое место отображается как задание с +20. Кнопка открывает камеру через `getUserMedia` (задняя камера). Если live-камера недоступна, используется `<input capture="environment">`. Кадр сжимается, загружается в `photos`, делается `insert` в `visits`. Баллы начисляются на стороне базы.

### Друзья

У каждого профиля есть `code` из 6 символов. Заявка - RPC `send_friend_request(p_code)`, ответ - `respond_friend_request(p_id, p_accept)`, удаление - `remove_friend(p_friend)`. Ссылка-приглашение: в Telegram `t.me/mestovmeste_bot?start=f_<код>`, в браузере `?invite=<код>`.

### Прогулки (`walks.js`)

Размеры `SIZES` (short, mid, long), время в месте по категории `DWELL`, скорость 4.5 км/ч с поправкой на петляние 1.25. Маршрут сохраняется в `plans` (route, km, minutes, path, starts_at), приглашённые в `plan_members` со статусом ответа.

### Трендовые места (`trends.js`)

POST в функцию `trends` с `{ city, refresh }`. Ответ `{ places: [...], updated_at, stale?, busy? }`. Если `busy`, кто-то уже запустил поиск, фронтенд ждёт 15 секунд и повторяет (до 6 раз, таймаут 120 секунд). Ошибка `no_key` значит, что в секретах функции нет ключа ИИ. Трендовым местам выдаётся стабильный id `t-<хеш>`, в базу они не пишутся.

### Подборка 500 мест (`curated.js`)

Данные в `moscow.json`, свои категории `CUR_CATS` (eat, culture, photo, walk) и уровни цен. Опрос интересов и маршрут на день.

### Карта (`gmap.js`)

Объект, похожий на Leaflet `L`, поверх `mapgl`: метки как `HtmlMarker`, круги, линии. Стиль 2ГИС загружается по ключу. Режим «Неоновый город» перекрашивает стиль в неоновые цвета и меняет деревья на пальмы. Если скрипт `mapgl.2gis.com/api/js/v1` не загрузился, остаётся настоящий Leaflet с тайлами OpenStreetMap.

## Выкладка

Любой пуш в main публикует сайт на GitHub Pages. Edge Functions выкладываются отдельно через Supabase CLI (`supabase functions deploy <имя>`). Миграции базы применяются через SQL Editor в панели Supabase или `supabase db push`.
