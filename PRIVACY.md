# Privacy Policy — Aether for FACEIT (v4.4.0)

**Effective date / Дата вступления в силу:** 2026-12-25  
**Author & Contact / Автор и контакт:** malstach ([https://t.me/malstach](https://t.me/malstach))

---

## English

### 1. Zero Ads, Zero Telemetry & Minimal Backend
**Aether for FACEIT** contains **no advertising, no telemetry, no tracking, no usage analytics, and no user accounts**. It does not collect, sell, or transmit your browsing history, FACEIT account credentials, or match statistics.
- **No external analytics or tracking scripts** (no Google Analytics, Sentry, Mixpanel, etc.).
- **No remote code execution.** All extension scripts, styles, and WebGL2 shaders are bundled locally inside the package.
- **Single minimal developer backend:** The only developer-operated backend is `https://aether-api.vlapstats.workers.dev` (Cloudflare Worker + D1 + KV), which serves strictly two features: the read-only community badges feed (§4) and the optional Sound Workshop (§5). On Firefox, the extension declares `data_collection_permissions: ["technicalAndInteraction"]` solely to reflect these two disclosed network interactions.

### 2. Local Browser Storage
All user settings, custom presets, element-hiding rules, custom fonts, uploaded images, imported video wallpapers, custom event sound clips, and optional Match QoL preferences are stored and processed locally inside your browser:
- `chrome.storage.local` (split across `aether_settings` — including `soundEvents`, `aether_gallery_index`, `aether_wp_*`, `aether_custom_font`, `aether_user_hidden`, `aether_hidden_seeded`, `aether_previous_look`, `aether_dismissed_update_version`, `aether_badges_cache`, `aether_sound_workshop_likes`)
- `chrome.storage.session` (ephemeral panel and update state: `aether_open_panel_windows`, `aether_fallback_popup_window_id`, `aether_pending_update`, `aether_last_update_check`, cleared automatically when the browser closes)
- IndexedDB `AetherVideoDB` (on the `faceit.com` origin) for local MP4/WebM video files and video folders imported from Steam Wallpaper Engine
- IndexedDB `AetherSoundDB` (on the extension origin: `chrome-extension://` / `moz-extension://`) for local MP3/OGG/WAV event sound clips (`0.05–15 s`, `≤ 1 MiB` / `1,048,576 bytes` each, up to `64` locally saved clips across 4 events: `matchFound`, `matchAccepted`, `serverReady`, `partyInvite`)
- `localStorage` (`aether_panel_lang` on the extension origin for the Studio UI language; `aether_boot_cache_v1` on the `faceit.com` origin for visual-token boot caching)
- `sessionStorage` on `faceit.com` (`aether_reload_notice_dismissed`, `aether_lum_v2:*`, cleared when the tab session ends) and persistent `CacheStorage` on `faceit.com` (`aether-perf-cache-v1`, local cache for parsed FACEIT stylesheet accent rules and wallpaper luminance until cleared)

**No user-created data leaves your device** unless you manually export a `.aether` or `.json` backup file, copy an `AETHER1:` share code, import an image from a URL / Pinterest, or voluntarily interact with the optional Sound Workshop (browse, download, like, or submit a sound). Automatic read-only requests—the community badges feed (§4), cookie-free FACEIT stylesheet reads (§3), and native update checks (§6)—transmit no user data (only standard HTTPS request metadata, such as your IP address, reaches the hosting edge).

### 3. Permissions Justification
- **`storage` & `unlimitedStorage`**: Required to save theme settings, custom presets, local images, uploaded fonts, badges cache, sound event mappings, and Workshop likes locally in browser storage without hitting the default quota (local video and audio binaries are stored in IndexedDB; `.aether` / `.json` backups are imported and exported manually by the user).
- **`sidePanel`**: Required on Chromium browsers to render the native Side Panel studio (`Alt+F` or toolbar icon). Firefox uses its native Sidebar (`sidebar_action`); other browsers without Side Panel support fall back to a single local popup window.
- **`contextMenus`**: Required for the right-click menu item on `faceit.com` (to open Aether Studio) and for optional Pinterest right-click image import items, which appear only after you grant the optional Pinterest permission.
- **Host permissions (`https://*.faceit.com/*`, `https://*.faceit-cdn.net/*`)**: Used on `faceit.com` to apply visual themes, backdrops, element-hiding rules, local event sound alerts, read-only community badges, and optional client-side Match QoL helpers, and on `faceit-cdn.net` to read public FACEIT stylesheets cookie-free (`credentials: 'omit'`) so the extension can mirror FACEIT's brand accent color onto surfaces and buttons.
- **Optional host permissions (`https://*.pinterest.com/*`, `https://*.pinterest.ru/*`, `https://pin.it/*`, `https://*.pinimg.com/*`)**: **Disabled by default** and never requested on install. Requested only when you explicitly enable Pinterest integration or paste a Pinterest URL to import a backdrop. You can revoke this permission at any time in the extension's Settings menu or on your browser's Extensions management page.

### 4. Community Badges Feed (Read-Only)
To display small community role badges (Creator / Tester / VIP / Contributor) with a local hover/click info card next to matching nicknames on FACEIT, the extension background script periodically (every 5 minutes, with a 15-minute retry delay on errors and a 15-second minimum wait on manual refresh) performs a cookie-free (`credentials: 'omit'`, `redirect: 'error'`) read-only HTTPS GET request to `https://aether-api.vlapstats.workers.dev/v1/badges.json` (capped at `256 KiB` / `262,144 bytes`, strictly validated JSON schema with no HTML or remote images).
- **Zero user data transmitted:** No nicknames you view, no FACEIT account IDs, no cookies, and no telemetry are ever sent in this request (the Cloudflare hosting edge receives only standard HTTPS request metadata, such as your IP address).
- **Optional links & expiration:** Badges may include an optional public link strictly limited to the allowlist `t.me`, `twitch.tv`, or `youtube.com/@...` (set manually by the developer), as well as an optional expiration timestamp (`expiresAt`). Expired badges stop appearing immediately and are removed from the database during the daily cleanup (`03:00 UTC`).
- **Local matching & removal:** All nickname matching happens strictly locally in your browser against `aether_badges_cache` in `chrome.storage.local`. If your FACEIT nickname is listed and you want your badge updated or removed, contact the author (§8).

### 5. Sound Workshop, Local Limits & Data Retention
The optional Sound Workshop lets you browse, preview, download, like, and voluntarily submit short event sound clips (`MP3 / OGG / WAV`).
- **Local & submission audio limits:** Audio clips must be `MP3`, `OGG`, or `WAV`, between `0.05` and `15` seconds long, and `≤ 1 MiB` (`1,048,576 bytes`). Up to `64` clips can be stored locally in IndexedDB `AetherSoundDB` and assigned to `4` FACEIT events: `matchFound`, `matchAccepted`, `serverReady`, and `partyInvite`.
- **Cookie-free browsing & downloads:** Fetching the catalog (`GET /v1/sounds`) and downloading audio (`GET /v1/sounds/:id/audio`) happen **only** when you explicitly open the Sound Workshop, without cookies and without any FACEIT account data (the Cloudflare hosting edge receives only standard HTTPS request metadata, such as your IP address).
- **Anti-abuse IP hashing (likes & submissions only):** Only when you explicitly click Like (`POST /v1/sounds/:id/like`) or submit a sound (`POST /v1/sounds`), the Worker reads the edge client IP (`cf-connecting-ip`), truncates IPv6 addresses to `/64`, and stores a **one-way salted SHA-256 hash** (the **raw IP address is never stored** in D1 or KV) strictly for like deduplication, rate limiting, and temporary anti-spam mutes.
- **Voluntary sound submissions:** When you voluntarily submit a sound, you upload the audio file (`MP3 / OGG / WAV`, `0.05–15 s`, `≤ 1 MiB`), a title, a FACEIT event tag (`matchFound`, `matchAccepted`, `serverReady`, or `partyInvite`), and an optional author pseudonym. The submission is forwarded to the developer's private Telegram pre-moderation bot and published to the public catalog only after manual approval; rejected submissions are deleted immediately from D1 and KV.
- **Data retention schedule (verified backend limits, daily cleanup at `03:00 UTC`):**
  - **Rate-limit counters (`rate_limits`):** `1-hour` window (`60` likes/hour, `5` submissions/hour); expired records are purged daily at `03:00 UTC`.
  - **Temporary anti-spam mutes (`muted_hashes`):** `7 days`; expired records are purged daily at `03:00 UTC`.
  - **Pending submissions:** Pending audio files in KV expire automatically after `14 days` (`1,209,600 s`) if unreviewed, and expired pending metadata rows in D1 are purged daily at `03:00 UTC`; rejected or muted submissions are deleted immediately. When approved, the audio moves to the public catalog and the internal one-way submission hash (`submitter_hash`) is cleared (`NULL`) immediately upon approval.
  - **Sound likes (`sound_likes`):** Per-sound one-way voter hashes are retained for as long as the approved sound remains in the catalog (for like deduplication) and are deleted atomically if the sound is removed.
  - **Moderation audit log (`admin_audit_log`):** Retains only the latest `200` administrative actions (action type, item ID/target, short note, timestamp — no raw IPs or user accounts), trimmed daily at `03:00 UTC`. Ephemeral moderation dialog state expires after `5 minutes` (`300 s`) and is purged daily.
- **No external video/audio ripping:** The extension does **not** download media from YouTube or third-party streaming sites.

### 6. Native Extension Update Checks
Where supported by the browser, the background script invokes the browser-native `runtime.requestUpdateCheck()` API (throttled to at most once every 30 minutes, with no automatic tab reload) solely to query the browser's extension store update service and show a dismissible update notice. Browsers without this API (such as Firefox) skip the check automatically.

### 7. Third-Party Services
- **Cloudflare Workers / D1 / KV:** Hosts the minimal `aether-api` backend (`https://aether-api.vlapstats.workers.dev`) used strictly for the community badges JSON feed and the optional Sound Workshop.
- **Telegram Bot API:** Used exclusively on the backend to deliver voluntary Sound Workshop submissions to the developer's private pre-moderation chat (not contacted directly by your browser).
- **Optional URL / Pinterest image import:** When you explicitly import an image from a URL or via the optional Pinterest integration, the background script performs a direct cookie-free (`credentials: 'omit'`) HTTPS request from your browser to that image host (not proxied through `aether-api.vlapstats.workers.dev`) solely to download and cache the image locally; the destination host receives standard HTTPS request metadata such as your IP address.

### 8. Contact & Deletion Requests
For privacy questions, data inquiries, or requests to remove an approved Sound Workshop clip (include the sound title or ID) or update/remove a community badge entry (include your FACEIT nickname), contact the author: [https://t.me/malstach](https://t.me/malstach).

---

## Русский

### 1. Без рекламы, телеметрии и с минимальным бэкендом
Расширение **Aether for FACEIT** работает **без рекламы, телеметрии, трекинга, аналитики использования и аккаунтов**. Оно не собирает, не продаёт и не передаёт историю браузера, учётные данные FACEIT или статистику матчей.
- **Без внешних скриптов аналитики и трекеров** (нет Google Analytics, Sentry, Mixpanel и др.).
- **Без удалённого исполнения кода.** Все скрипты, стили и WebGL2-шейдеры расширения встроены локально в пакет.
- **Единственный минимальный бэкенд разработчика:** `https://aether-api.vlapstats.workers.dev` (Cloudflare Worker + D1 + KV) обслуживает исключительно две функции — ленту бейджей сообщества только для чтения (§4) и опциональную Мастерскую звуков (§5). В Firefox манифест объявляет `data_collection_permissions: ["technicalAndInteraction"]` исключительно ради этих двух раскрытых сетевых функций.

### 2. Локальное хранение в браузере
Все настройки темы, пользовательские пресеты, правила скрытия блоков, шрифты, загруженные изображения, локальные видеообои, свои звуки событий и настройки опционального Match QoL хранятся и обрабатываются локально в вашем браузере:
- `chrome.storage.local` (раздельно: `aether_settings` — включая `soundEvents`, `aether_gallery_index`, `aether_wp_*`, `aether_custom_font`, `aether_user_hidden`, `aether_hidden_seeded`, `aether_previous_look`, `aether_dismissed_update_version`, `aether_badges_cache`, `aether_sound_workshop_likes`);
- `chrome.storage.session` (временное состояние панели и обновлений: `aether_open_panel_windows`, `aether_fallback_popup_window_id`, `aether_pending_update`, `aether_last_update_check`, очищается автоматически при закрытии браузера);
- IndexedDB `AetherVideoDB` (в хранилище `origin` сайта `faceit.com`) для локальных видеообоев MP4/WebM и видеопапок, импортированных из Steam Wallpaper Engine;
- IndexedDB `AetherSoundDB` (в хранилище `origin` расширения: `chrome-extension://` / `moz-extension://`) для локальных аудиоклипов событий MP3/OGG/WAV (`0,05–15 с`, `≤ 1 МиБ` / `1 048 576 байт` каждый, до `64` сохранённых клипов для 4 событий: `matchFound`, `matchAccepted`, `serverReady`, `partyInvite`);
- `localStorage` (`aether_panel_lang` в хранилище расширения — язык интерфейса Студии; `aether_boot_cache_v1` на `faceit.com` — кэш визуальных токенов при старте страницы);
- `sessionStorage` на `faceit.com` (`aether_reload_notice_dismissed`, `aether_lum_v2:*`, очищается по завершении сессии вкладки) и постоянный локальный `CacheStorage` на `faceit.com` (`aether-perf-cache-v1` — кэш разобранных CSS-правил акцента и яркости обоев до очистки данных сайта).

**Пользовательские данные не покидают ваше устройство**, если вы сами не экспортируете резервную копию `.aether` / `.json`, не копируете код темы `AETHER1:`, не импортируете изображение по URL / из Pinterest и не взаимодействуете добровольно с опциональной Мастерской звуков (просмотр, скачивание, лайк или отправка звука). Автоматические запросы только для чтения — лента бейджей (§4), чтение публичных CSS-файлов FACEIT без cookies (§3) и нативная проверка обновлений (§6) — не передают пользовательские данные (граничный сервер хостинга получает лишь стандартные метаданные HTTPS-запроса, например IP-адрес).

### 3. Обоснование разрешений
- **`storage` и `unlimitedStorage`**: сохранение настроек темы, пресетов, локальных изображений, загруженных шрифтов, кэша бейджей, привязок звуков и лайков Мастерской в хранилище браузера без упирания в базовую квоту (локальные видео и аудиофайлы хранятся в IndexedDB; резервные копии `.aether` / `.json` импортируются и экспортируются пользователем вручную).
- **`sidePanel`**: отображение нативной боковой панели Студии в Chromium-браузерах (`Alt+F` или иконка расширения). В Firefox используется нативная боковая панель (`sidebar_action`); другие браузеры без поддержки Side Panel открывают отдельное локальное всплывающее окно.
- **`contextMenus`**: пункт контекстного меню на страницах `faceit.com` (для открытия Aether Studio) и опциональные пункты импорта изображений из Pinterest, которые появляются только после выдачи опционального разрешения Pinterest.
- **Разрешения на доступ к сайтам (`https://*.faceit.com/*`, `https://*.faceit-cdn.net/*`)**: на `faceit.com` — применение визуальной темы, фонов, правил скрытия блоков, локальных звуковых уведомлений, бейджей сообщества и опциональных клиентских помощников Match QoL; на `faceit-cdn.net` — чтение публичных CSS-файлов FACEIT без cookies (`credentials: 'omit'`), чтобы автоматически подстраивать цвета поверхностей и кнопок под выбранный акцент.
- **Опциональные разрешения на доступ к сайтам (`https://*.pinterest.com/*`, `https://*.pinterest.ru/*`, `https://pin.it/*`, `https://*.pinimg.com/*`)**: **отключены по умолчанию** и никогда не запрашиваются при установке. Запрашиваются только по вашему явному действию — при включении интеграции Pinterest или вставке ссылки Pinterest для импорта фона. Разрешение можно отозвать в любой момент в меню настроек расширения или на странице управления расширениями вашего браузера.

### 4. Лента бейджей сообщества (только для чтения)
Для отображения небольших значков ролей сообщества (создатель, тестировщик, VIP, участник разработки) с локальной всплывающей карточкой по наведению или клику рядом с никнеймами на FACEIT фоновый скрипт периодически (раз в 5 минут, с паузой 15 минут при ошибке и минимальным интервалом 15 секунд при ручном обновлении) выполняет HTTPS GET-запрос только для чтения без cookies (`credentials: 'omit'`, `redirect: 'error'`) к `https://aether-api.vlapstats.workers.dev/v1/badges.json` (лимит `256 КиБ` / `262 144 байта`, строгая проверка JSON-схемы без HTML и внешних картинок).
- **Пользовательские данные не передаются:** ни просматриваемые никнеймы, ни ID аккаунта FACEIT, ни cookies, ни телеметрия никогда не отправляются (граничный сервер Cloudflare получает лишь стандартные метаданные HTTPS-запроса, например IP-адрес).
- **Опциональные ссылки и срок действия:** бейджи могут содержать опциональную публичную ссылку строго из белого списка `t.me`, `twitch.tv` или `youtube.com/@...` (задаётся разработчиком вручную), а также опциональный срок действия (`expiresAt`). Истёкшие бейджи сразу перестают отображаться и удаляются из базы при ежедневной очистке (`03:00 UTC`).
- **Локальное сопоставление и удаление:** сопоставление никнеймов выполняется полностью локально по кэшу `aether_badges_cache` в `chrome.storage.local`. Если ваш никнейм FACEIT есть в списке и вы хотите обновить или удалить бейдж, свяжитесь с автором (§8).

### 5. Мастерская звуков, локальные лимиты и сроки хранения данных
Опциональная Мастерская звуков позволяет искать, прослушивать, скачивать, лайкать и добровольно отправлять короткие звуковые клипы для событий FACEIT (`MP3 / OGG / WAV`).
- **Лимиты локальных и отправляемых звуков:** формат `MP3`, `OGG` или `WAV`, длительность `0,05–15 с`, размер `≤ 1 МиБ` (`1 048 576 байт`). Локально в IndexedDB `AetherSoundDB` можно сохранить до `64` клипов и назначить их на `4` события FACEIT: `matchFound`, `matchAccepted`, `serverReady`, `partyInvite`.
- **Каталог и скачивание без cookies:** запросы каталога (`GET /v1/sounds`) и скачивание аудио (`GET /v1/sounds/:id/audio`) выполняются **только** при явном открытии Мастерской, без cookies и без данных аккаунта FACEIT (граничный сервер Cloudflare получает лишь стандартные метаданные HTTPS-запроса, например IP-адрес).
- **Антиспам-хэширование IP (только при лайке или отправке):** исключительно при явном лайке (`POST /v1/sounds/:id/like`) или отправке звука (`POST /v1/sounds`) Worker берёт клиентский IP с граничного узла (`cf-connecting-ip`), усекает IPv6 до `/64` и сохраняет **односторонний хэш SHA-256 с секретной солью** (**исходный IP-адрес никогда не сохраняется** в D1 или KV) строго для дедупликации лайков, ограничения частоты запросов и временной блокировки при спаме.
- **Добровольная отправка звука:** вы передаёте аудиофайл (`MP3 / OGG / WAV`, `0,05–15 с`, `≤ 1 МиБ`), название, тег события FACEIT (`matchFound`, `matchAccepted`, `serverReady` или `partyInvite`) и опциональный псевдоним автора. Заявка пересылается в приватный Telegram-бот премодерации разработчика и публикуется в публичном каталоге только после ручного одобрения; отклонённые заявки удаляются немедленно из D1 и KV.
- **Сроки хранения данных (фактические лимиты бэкенда, ежедневная очистка в `03:00 UTC`):**
  - **Счётчики ограничения частоты (`rate_limits`):** окно `1 час` (`60` лайков/час, `5` отправок/час); истёкшие записи удаляются ежедневно в `03:00 UTC`.
  - **Временная блокировка при спаме (`muted_hashes`):** `7 дней`; истёкшие записи удаляются ежедневно в `03:00 UTC`.
  - **Заявки на модерации (`pending`):** аудиофайлы в KV автоматически истекают через `14 дней` (`1 209 600 с`), если заявка не рассмотрена, а просроченные `pending`-записи в D1 удаляются ежедневно в `03:00 UTC`; отклонённые и заблокированные заявки удаляются сразу. При одобрении аудио переносится в публичный каталог, а внутренний односторонний хэш отправителя (`submitter_hash`) сразу очищается (`NULL`).
  - **Лайки звуков (`sound_likes`):** односторонний хэш голосовавшего по каждому звуку хранится, пока одобренный звук находится в каталоге (для дедупликации лайков), и атомарно удаляется вместе со звуком.
  - **Журнал модерации (`admin_audit_log`):** хранит только последние `200` действий администратора (тип действия, ID/цель, краткая заметка, время — без исходных IP и аккаунтов пользователей) и обрезается ежедневно в `03:00 UTC`. Временное состояние диалога модерации истекает через `5 минут` (`300 с`) и очищается ежедневно.
- **Без скачивания с YouTube и сторонних сервисов:** расширение **не** загружает медиафайлы с YouTube или других сторонних стриминговых и видеосервисов.

### 6. Нативная проверка обновлений расширения
При наличии поддержки со стороны браузера фоновый скрипт вызывает нативный API `runtime.requestUpdateCheck()` (не чаще одного раза в 30 минут, без автоматической перезагрузки вкладки) исключительно для проверки обновлений в магазине расширений браузера и показа уведомления, которое можно закрыть. В браузерах без этого API (например, Firefox) проверка автоматически пропускается.

### 7. Сторонние сервисы
- **Cloudflare Workers / D1 / KV:** хостинг минимального бэкенда `aether-api` (`https://aether-api.vlapstats.workers.dev`) исключительно для ленты бейджей сообщества и опциональной Мастерской звуков.
- **Telegram Bot API:** используется только на стороне бэкенда для доставки добровольных заявок из Мастерской звуков в приватный чат премодерации разработчика (браузер напрямую к Telegram не обращается).
- **Опциональный импорт изображений по URL / Pinterest:** когда вы явно импортируете изображение по URL или через опциональную интеграцию с Pinterest, фоновый скрипт расширения выполняет прямой HTTPS-запрос без cookies (`credentials: 'omit'`) с вашего браузера к хосту изображения (без проксирования через `aether-api.vlapstats.workers.dev`) исключительно для загрузки и локального кэширования файла; целевой хост получает стандартные метаданные HTTPS-запроса, например IP-адрес.

### 8. Контакт и запросы на удаление
По вопросам приватности, обработки данных или запросам на удаление одобренного звука из Мастерской (укажите название или ID звука) либо обновление/удаление записи бейджа сообщества (укажите ваш никнейм FACEIT) свяжитесь с автором: [https://t.me/malstach](https://t.me/malstach).
