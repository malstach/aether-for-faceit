# Privacy Policy — Aether for FACEIT

**Effective date:** 2026-12-25  
**Author / Contact:** malstach ([https://t.me/malstach](https://t.me/malstach))

---

## English

### 1. Zero Ads, Zero Telemetry & Minimal Backend
**Aether for FACEIT** contains **no advertising, no telemetry, no tracking, no usage analytics, and no user accounts**. It does not collect, sell, or transmit your browsing history, FACEIT account credentials, or match statistics.
- **No external analytics or tracking scripts** (no Google Analytics, Sentry, Mixpanel, etc.).
- **No remote code execution.**
- **Single minimal developer backend:** The only developer-operated backend is `https://aether-api.vlapstats.workers.dev` (Cloudflare Worker + D1 + KV), which serves strictly two features: the read-only community badges feed and the optional Sound Workshop.

### 2. Local Browser Storage
All user settings, custom presets, element-hiding rules, custom fonts, uploaded images, imported video wallpapers, and custom audio files are stored locally inside your browser:
- `chrome.storage.local` (split across `aether_settings` [including `soundEvents`], `aether_gallery_index`, `aether_wp_*`, `aether_custom_font`, `aether_user_hidden`, `aether_hidden_seeded`, `aether_previous_look`, `aether_dismissed_update_version`, `aether_badges_cache`, `aether_sound_workshop_likes`)
- `chrome.storage.session` (ephemeral panel & update state: `aether_open_panel_windows`, `aether_fallback_popup_window_id`, `aether_pending_update`, `aether_last_update_check`, cleared when the browser closes)
- IndexedDB `AetherVideoDB` (on the `faceit.com` origin) for local MP4/WebM/Wallpaper Engine video files
- IndexedDB `AetherSoundDB` (on the extension origin: `chrome-extension://` / `moz-extension://`) for local MP3/OGG/WAV event sound files
- `localStorage` (`aether_panel_lang` in the Studio UI; `aether_boot_cache_v1` visual-token boot cache on `faceit.com`) and transient `sessionStorage` / `CacheStorage` (`aether_reload_notice_dismissed`, `aether_lum_v2:*`, `aether-perf-cache-v1`) for local UI notice state and wallpaper luminance caching

Nothing leaves your device unless you manually export a `.aether` or `.json` backup file, copy an `AETHER1:` share code, or voluntarily interact with the optional Sound Workshop (like or submit a sound).

### 3. Permissions Justification
- **`storage` & `unlimitedStorage`**: Required to persist theme settings, local custom images, fonts, custom audio metadata/likes, and `.aether` backups locally.
- **`sidePanel`**: Required on Chromium browsers to render the native Side Panel studio (`Alt+F` / toolbar icon); browsers without Side Panel support use Firefox's native Sidebar (`sidebar_action`) or a local singleton popup window fallback.
- **`contextMenus`**: Required for the FACEIT page context menu item and optional Pinterest right-click import.
- **Host permissions (`https://*.faceit.com/*`, `https://*.faceit-cdn.net/*`)**: Used to apply visual styling on FACEIT and to read public FACEIT stylesheets cookie-free (`credentials: 'omit'`) for surface and button mirroring.
- **Optional host permissions (`https://*.pinterest.com/*`, `https://*.pinterest.ru/*`, `https://pin.it/*`, `https://*.pinimg.com/*`)**: Requested **only** when you explicitly enable Pinterest integration or paste a Pinterest URL to import a backdrop. You can revoke this permission at any time in the extension settings popover or on your browser's extensions page.

### 4. Community Badges Feed (Read-Only)
To display small community badges (Creator / Tester / VIP / Contributor) with a local hover/click info card next to matching nicknames on FACEIT, the extension background script periodically (every 5 minutes, with a 15-minute backoff on failures and a 15-second cooldown on manual refresh) performs a cookie-free (`credentials: 'omit'`, `redirect: 'error'`) read-only HTTPS GET request to `https://aether-api.vlapstats.workers.dev/v1/badges.json` (capped at 256 KB, strictly validated schema with no HTML or remote images).
- **Zero user data transmitted:** No nicknames you view, no FACEIT account IDs, no cookies, and no telemetry are ever sent in this request (the hosting edge receives only standard HTTPS request metadata such as your IP address).
- **Optional links & expiration:** Badges may include an optional public link strictly limited to the allowlist `t.me`, `twitch.tv`, or `youtube.com/@...` (set manually by the developer), as well as an optional expiration timestamp (`expiresAt`).
- All nickname matching happens strictly locally in your browser against the cached file (`aether_badges_cache` in `chrome.storage.local`).

### 5. Sound Workshop & Voluntary Submissions
The optional Sound Workshop lets you browse, preview, download, like, and voluntarily submit short event sound clips (MP3/OGG/WAV).
- **Cookie-free browsing & downloads:** Fetching the catalog (`GET /v1/sounds`) and downloading audio (`GET /v1/sounds/:id/audio`) happen **only** when you explicitly open the Sound Workshop, without cookies and without any FACEIT account data.
- **Like & submission anti-abuse hashing:** Only when you explicitly click Like (`POST /v1/sounds/:id/like`) or submit a sound (`POST /v1/sounds`), the Worker computes and stores a **one-way salted SHA-256 hash of your IP address** (IPv6 addresses are truncated to `/64`; the **raw IP address is never stored**) strictly for like deduplication, rate limiting, and temporary anti-spam mutes.
- **Voluntary sound submissions:** When you voluntarily submit a sound, you upload the audio file (MP3/OGG/WAV, ≤ 1 MB, ≤ 15 s), a title, a FACEIT event tag, and an optional author pseudonym. The submission is forwarded to the developer's private Telegram pre-moderation bot and published to the public catalog only after manual approval; rejected submissions are deleted.
- **No external video/audio ripping:** The extension does **not** download media from YouTube or third-party streaming sites.

### 6. Native Extension Update Checks
Where supported by the browser, the background script may invoke the browser-native `runtime.requestUpdateCheck()` API (throttled to at most once every 30 minutes, with no automatic reload) solely to query the browser's store update service and show a dismissible update notice. Browsers without this API (such as Firefox) skip the check automatically.

### 7. Third-Party Services
- **Cloudflare Workers / D1 / KV:** Hosts the minimal `aether-api` backend (`https://aether-api.vlapstats.workers.dev`) used strictly for the community badges JSON feed and the optional Sound Workshop.
- **Telegram Bot API:** Used exclusively on the backend to deliver voluntary Sound Workshop submissions to the developer's private pre-moderation chat (not contacted directly by your browser).
- **Optional URL / Pinterest image import:** When you explicitly import an image from a URL or via the optional Pinterest integration, the background script performs a direct cookie-free (`credentials: 'omit'`) HTTPS request to that image host solely to download and cache the image locally (the destination host receives standard HTTP request metadata such as your IP address).

### 8. Contact
For privacy questions or data inquiries, contact the author: [https://t.me/malstach](https://t.me/malstach).

---

## Русский

### 1. Без рекламы, телеметрии и с минимальным бэкендом
Расширение **Aether for FACEIT** работает **без рекламы, телеметрии, трекинга, аналитики использования и аккаунтов**. Оно не собирает, не продаёт и не передаёт историю браузера, данные аккаунта FACEIT или статистику матчей.
- **Без систем аналитики и трекеров** (нет Google Analytics, Sentry, Mixpanel и др.).
- **Без удалённого исполнения кода.**
- **Единственный бэкенд разработчика:** `https://aether-api.vlapstats.workers.dev` (Cloudflare Worker + D1 + KV) обслуживает исключительно две функции — read-only фид бейджей сообщества и опциональную Мастерскую звуков.

### 2. Локальное хранение в браузере
Все настройки темы, пользовательские пресеты, правила скрытия блоков, шрифты, изображения, локальные видео-обои и загруженные звуки хранятся локально в вашем браузере:
- `chrome.storage.local` (раздельно: `aether_settings` [включая `soundEvents`], `aether_gallery_index`, `aether_wp_*`, `aether_custom_font`, `aether_user_hidden`, `aether_hidden_seeded`, `aether_previous_look`, `aether_dismissed_update_version`, `aether_badges_cache`, `aether_sound_workshop_likes`);
- `chrome.storage.session` (временное состояние панели и обновлений: `aether_open_panel_windows`, `aether_fallback_popup_window_id`, `aether_pending_update`, `aether_last_update_check`, очищается при закрытии браузера);
- IndexedDB `AetherVideoDB` (в origin `faceit.com`) для локальных видео-обоев MP4/WebM и импорта из Steam Wallpaper Engine;
- IndexedDB `AetherSoundDB` (в origin расширения: `chrome-extension://` / `moz-extension://`) для локальных аудиофайлов событий MP3/OGG/WAV;
- `localStorage` (`aether_panel_lang` в Студии; `aether_boot_cache_v1` — кэш визуальных токенов на `faceit.com`) и временные `sessionStorage` / `CacheStorage` (`aether_reload_notice_dismissed`, `aether_lum_v2:*`, `aether-perf-cache-v1`) для локального состояния уведомлений и кэша яркости обоев.

Ничего не покидает ваше устройство, кроме ручного экспорта резервной копии `.aether` / `.json`, копирования кода темы `AETHER1:` или явного действия в опциональной Мастерской звуков (лайк или отправка звука).

### 3. Обоснование разрешений и опциональный Pinterest
- **`storage` и `unlimitedStorage`**: сохранение настроек темы, локальных изображений, шрифтов, метаданных/лайков звуков и резервных копий `.aether` в браузере.
- **`sidePanel`**: отображение нативной боковой панели в Chromium-браузерах (`Alt+F` / иконка); браузеры без поддержки Side Panel используют нативную боковую панель Firefox (`sidebar_action`) или локальное окно-fallback.
- **`contextMenus`**: пункт контекстного меню на страницах `faceit.com` и опциональное сохранение изображений из Pinterest.
- **Host permissions (`https://*.faceit.com/*`, `https://*.faceit-cdn.net/*`)**: применение темы на FACEIT и чтение публичных CSS-файлов FACEIT без cookies (`credentials: 'omit'`) для зеркалирования поверхностей и кнопок.
- **Optional host permissions (`https://*.pinterest.com/*`, `https://*.pinterest.ru/*`, `https://pin.it/*`, `https://*.pinimg.com/*`)**: отключены по умолчанию и запрашиваются **только** по вашему явному действию (тумблер в настройках или вставка ссылки Pinterest). Разрешение можно отозвать в любой момент.

### 4. Фид бейджей сообщества (read-only)
Для отображения небольших значков сообщества (создатель, тестировщики, VIP, участники разработки) с локальной всплывающей карточкой рядом с никнеймами на FACEIT фоновый скрипт периодически (раз в 5 минут, с паузой 15 минут при ошибке и cooldown 15 секунд при ручном обновлении) выполняет read-only HTTPS GET-запрос без cookies (`credentials: 'omit'`, `redirect: 'error'`) к `https://aether-api.vlapstats.workers.dev/v1/badges.json` (лимит 256 КБ, строгая схема без HTML и внешних картинок).
- **Пользовательские данные не отправляются:** ни просматриваемые ники, ни ID аккаунта, ни cookies, ни телеметрия никогда не передаются (edge-сервер получает лишь стандартные метаданные HTTPS-запроса, например IP-адрес).
- **Опциональные ссылки и срок действия:** бейджи могут содержать опциональную публичную ссылку строго из белого списка `t.me` / `twitch.tv` / `youtube.com/@...` (задаётся разработчиком вручную) и опциональный срок действия (`expiresAt`).
- Сопоставление ников выполняется полностью локально по кэшу `aether_badges_cache` в `chrome.storage.local`.

### 5. Мастерская звуков и добровольная отправка
Опциональная Мастерская звуков позволяет искать, прослушивать, скачивать, лайкать и добровольно отправлять короткие звуки для событий FACEIT (MP3/OGG/WAV).
- **Каталог и скачивание без cookies:** запросы каталога (`GET /v1/sounds`) и скачивание аудио (`GET /v1/sounds/:id/audio`) выполняются **только** при явном открытии Мастерской, без cookies и без данных аккаунта FACEIT.
- **Хэширование IP для антиспама:** только при явном лайке (`POST /v1/sounds/:id/like`) или отправке звука (`POST /v1/sounds`) Worker вычисляет и сохраняет **односторонний солёный SHA-256 хэш IP** (IPv6 усекается до `/64`; **сырой IP не сохраняется**) исключительно для дедупликации лайков, rate-limiting и временного антиспам-мута.
- **Добровольная отправка звука:** пользователь передаёт аудиофайл (MP3/OGG/WAV ≤ 1 МБ, ≤ 15 с), название, событие и опциональный псевдоним автора. Заявка пересылается в приватный Telegram-бот премодерации разработчика и публикуется в каталоге только после одобрения (иначе удаляется).
- **Без скачивания с YouTube и сторонних сайтов:** внутри расширения нет загрузки медиа с YouTube или других видеохостингов.

### 6. Нативная проверка обновлений расширения
При наличии поддержки со стороны браузера фоновый скрипт вызывает нативный API `runtime.requestUpdateCheck()` (не чаще одного раза в 30 минут, без автоматической перезагрузки вкладки) исключительно для опроса каталога обновлений браузера и показа закрываемого уведомления. В браузерах без этого API (например, Firefox) проверка автоматически пропускается.

### 7. Сторонние сервисы
- **Cloudflare Workers / D1 / KV:** хостинг минимального бэкенда `aether-api` (`https://aether-api.vlapstats.workers.dev`) исключительно для фида бейджей сообщества и опциональной Мастерской звуков.
- **Telegram Bot API:** используется только на стороне бэкенда для доставки добровольных заявок из Мастерской звуков в приватный чат премодерации разработчика (браузер напрямую к Telegram не обращается).
- **Опциональный импорт изображений по URL / Pinterest:** когда вы явно импортируете изображение по URL или через опциональную интеграцию с Pinterest, фоновый скрипт расширения выполняет прямой HTTPS-запрос без cookies (`credentials: 'omit'`) к хосту изображения исключительно для его загрузки и локального кэширования (хост получает только стандартные метаданные HTTP-запроса, например IP-адрес).

### 8. Контакт
По любым вопросам о приватности: [https://t.me/malstach](https://t.me/malstach).
