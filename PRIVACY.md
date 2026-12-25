# Privacy Policy — Aether for FACEIT

**Effective date:** 2026-12-23  
**Author / Contact:** malstach ([https://t.me/malstach](https://t.me/malstach))

---

## English

### 1. Zero Data Collection & Zero Telemetry
**Aether for FACEIT** does **not** collect, track, sell, or transmit any personal data, browsing history, FACEIT account credentials, match statistics, or usage analytics.
- **No external analytics or tracking scripts** (no Google Analytics, Sentry, Mixpanel, etc.).
- **No remote code execution** and **no developer-operated backend servers**.

### 2. Strictly Local Browser Storage
All user settings, custom presets, element-hiding rules, custom fonts, uploaded images, and imported video wallpapers are stored **strictly locally** inside your browser:
- `chrome.storage.local` (split across `aether_settings`, `aether_gallery_index`, `aether_wp_*`, `aether_custom_font`, `aether_user_hidden`, `aether_hidden_seeded`, `aether_previous_look`, `aether_dismissed_update_version`, `aether_badges_cache`)
- `chrome.storage.session` (ephemeral panel & update state: `aether_open_panel_windows`, `aether_fallback_popup_window_id`, `aether_pending_update`, `aether_last_update_check`, cleared when the browser closes)
- IndexedDB (`AetherVideoDB` on `faceit.com` origin) for local MP4/WebM/Wallpaper Engine video files
- `localStorage` (`aether_panel_lang` in the Studio UI; `aether_boot_cache_v1` visual-token boot cache on `faceit.com`) and transient `sessionStorage` / `CacheStorage` (`aether_reload_notice_dismissed`, `aether_lum_v2:*`, `aether-perf-cache-v1`) for local UI notice state and wallpaper luminance caching

Nothing leaves your device unless you manually export a `.aether` or `.json` backup file, or copy an `AETHER1:` share code.

### 3. Permissions Justification
- **`storage` & `unlimitedStorage`**: Required to persist theme settings, local custom images, fonts, and `.aether` backups locally.
- **`sidePanel`**: Required on Chromium browsers to render the native Side Panel studio (`Alt+F` / toolbar icon); browsers without Side Panel support use Firefox's native Sidebar (`sidebar_action`) or a local singleton popup window fallback.
- **`contextMenus`**: Required for the FACEIT page context menu item and optional Pinterest right-click import.
- **Host permissions (`https://*.faceit.com/*`, `https://*.faceit-cdn.net/*`)**: Used to apply visual styling on FACEIT and to read public FACEIT stylesheets cookie-free (`credentials: 'omit'`) for surface and button mirroring.
- **Optional host permissions (`https://*.pinterest.com/*`, `https://*.pinterest.ru/*`, `https://pin.it/*`, `https://*.pinimg.com/*`)**: Requested **only** when you explicitly enable Pinterest integration or paste a Pinterest URL to import a backdrop. You can revoke this permission at any time in the extension settings popover or on your browser's extensions page.

### 4. Static Read-Only Community Badges Feed
To display small community badges (Creator / Tester / VIP / Contributor) with a local hover/click info card (and an author link to [https://t.me/malstach](https://t.me/malstach) on the Creator badge) next to matching nicknames on FACEIT, the extension background script periodically (every 6 hours, with a 15-minute backoff on failures) performs a cookie-free (`credentials: 'omit'`, `redirect: 'error'`) read-only HTTPS GET request to a static public `badges.json` file (`https://raw.githubusercontent.com/malstach/aether-for-faceit/main/badges.json`, capped at 256 KB, strictly validated schema with no HTML or remote images).
- **Zero user data transmitted:** No nicknames you view, no FACEIT account IDs, no cookies, and no telemetry are ever sent in this request (the hosting server only receives standard HTTPS request metadata such as your IP address).
- All nickname matching happens strictly locally in your browser against the cached file (`aether_badges_cache` in `chrome.storage.local`).

### 5. Native Extension Update Checks
Where supported by the browser, the background script may invoke the browser-native `runtime.requestUpdateCheck()` API (throttled to at most once every 30 minutes, with no automatic reload) solely to query the browser's store update service and show a dismissible update notice. Browsers without this API (such as Firefox) skip the check automatically.

### 6. Third-Party Services
When you explicitly choose to import an image from a URL or via the optional Pinterest integration, your browser makes a direct cookie-free (`credentials: 'omit'`) HTTPS request from the extension background script to that image host solely to download and cache the image locally (the destination host receives standard HTTP request metadata such as your IP address).

### 7. Contact
For privacy questions or data inquiries, contact the author: [https://t.me/malstach](https://t.me/malstach).

---

## Русский

### 1. Отсутствие телеметрии и сбора данных
Расширение **Aether for FACEIT** **не собирает, не отслеживает и не передаёт** никакие персональные данные, историю браузера, данные аккаунта FACEIT или аналитику использования.
- **Без систем аналитики и трекеров** (нет Google Analytics, Sentry, Mixpanel и др.).
- **Без удалённых скриптов и собственных серверов**.

### 2. Локальное хранение в браузере
Все настройки темы, пользовательские пресеты, правила скрытия блоков, шрифты, изображения и локальные видео-обои хранятся **исключительно локально** в вашем браузере:
- `chrome.storage.local` (раздельно: `aether_settings`, `aether_gallery_index`, `aether_wp_*`, `aether_custom_font`, `aether_user_hidden`, `aether_hidden_seeded`, `aether_previous_look`, `aether_dismissed_update_version`, `aether_badges_cache`);
- `chrome.storage.session` (временное состояние панели и обновлений: `aether_open_panel_windows`, `aether_fallback_popup_window_id`, `aether_pending_update`, `aether_last_update_check`, очищается при закрытии браузера);
- IndexedDB (`AetherVideoDB` в origin `faceit.com`) для локальных видео-обоев MP4/WebM и импорта из Steam Wallpaper Engine;
- `localStorage` (`aether_panel_lang` в Студии; `aether_boot_cache_v1` — кэш визуальных токенов на `faceit.com`) и временные `sessionStorage` / `CacheStorage` (`aether_reload_notice_dismissed`, `aether_lum_v2:*`, `aether-perf-cache-v1`) для локального состояния уведомлений и кэша яркости обоев.

Ничего не покидает ваше устройство, кроме ручного экспорта резервной копии `.aether` / `.json` или копирования кода темы `AETHER1:`.

### 3. Обоснование разрешений и опциональный Pinterest
- **`storage` и `unlimitedStorage`**: сохранение настроек темы, локальных изображений, шрифтов и резервных копий `.aether` в браузере.
- **`sidePanel`**: отображение нативной боковой панели в Chromium-браузерах (`Alt+F` / иконка); браузеры без поддержки Side Panel используют нативную боковую панель Firefox (`sidebar_action`) или локальное окно-fallback.
- **`contextMenus`**: пункт контекстного меню на страницах `faceit.com` и опциональное сохранение изображений из Pinterest.
- **Host permissions (`https://*.faceit.com/*`, `https://*.faceit-cdn.net/*`)**: применение темы на FACEIT и чтение публичных CSS-файлов FACEIT без cookies (`credentials: 'omit'`) для зеркалирования поверхностей и кнопок.
- **Optional host permissions (`https://*.pinterest.com/*`, `https://*.pinterest.ru/*`, `https://pin.it/*`, `https://*.pinimg.com/*`)**: отключены по умолчанию и запрашиваются **только** по вашему явному действию (тумблер в настройках или вставка ссылки Pinterest). Разрешение можно отозвать в любой момент.

### 4. Статический файл бейджей сообщества (read-only)
Для отображения небольших значков сообщества (создатель, тестировщики, VIP, участники разработки) с локальной всплывающей карточкой (и ссылкой на автора [https://t.me/malstach](https://t.me/malstach) в карточке создателя) рядом с никнеймами на FACEIT фоновый скрипт раз в 6 часов (с паузой 15 минут при ошибке) выполняет read-only HTTPS GET-запрос без cookies (`credentials: 'omit'`, `redirect: 'error'`) к публичному статическому файлу `badges.json` (`https://raw.githubusercontent.com/malstach/aether-for-faceit/main/badges.json`, лимит 256 КБ, строгая схема без HTML и внешних картинок).
- **Пользовательские данные не отправляются:** ни просматриваемые ники, ни ID аккаунта, ни cookies, ни телеметрия никогда не передаются (сервер получает лишь стандартные метаданные HTTPS-запроса, например IP-адрес).
- Сопоставление ников выполняется полностью локально по кэшу `aether_badges_cache` в `chrome.storage.local`.

### 5. Нативная проверка обновлений расширения
При наличии поддержки со стороны браузера фоновый скрипт вызывает нативный API `runtime.requestUpdateCheck()` (не чаще одного раза в 30 минут, без автоматической перезагрузки вкладки) исключительно для опроса каталога обновлений браузера и показа закрываемого уведомления. В браузерах без этого API (например, Firefox) проверка автоматически пропускается.

### 6. Сторонние сервисы
Когда вы явно импортируете изображение по URL или через опциональную интеграцию с Pinterest, фоновый скрипт расширения выполняет прямой HTTPS-запрос без cookies (`credentials: 'omit'`) к хосту изображения исключительно для его загрузки и локального кэширования (хост получает только стандартные метаданные HTTP-запроса, например IP-адрес).

### 7. Контакт
По любым вопросам о приватности: [https://t.me/malstach](https://t.me/malstach).
