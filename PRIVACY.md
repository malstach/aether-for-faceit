# Privacy Policy — Aether for FACEIT

**Effective date:** 2026-11-27  
**Author / Contact:** malstach ([https://t.me/malstach](https://t.me/malstach))

---

## English

### 1. Zero Data Collection & Zero Telemetry
**Aether for FACEIT** does **not** collect, track, sell, or transmit any personal data, browsing history, FACEIT account credentials, match statistics, or usage analytics.
- **No external analytics or tracking scripts** (no Google Analytics, Sentry, Mixpanel, etc.).
- **No remote code execution** and **no developer-operated backend servers**.

### 2. Strictly Local Browser Storage
All user settings, custom presets, element-hiding rules, custom fonts, uploaded images, and imported video wallpapers are stored **strictly locally** inside your browser:
- `chrome.storage.local` (split across `aether_settings`, `aether_gallery_index`, `aether_wp_*`, `aether_custom_font`, `aether_user_hidden`, `aether_hidden_seeded`)
- IndexedDB (`AetherVideoDB` on `faceit.com` origin) for local MP4/WebM/Wallpaper Engine video files
- `localStorage` (`aether_panel_lang`) for Side Panel UI language preference (`ru` / `en`)

Nothing leaves your device unless you manually export a `.aether` or `.json` backup file.

### 3. Permissions Justification
- **`storage` & `unlimitedStorage`**: Required to persist theme settings, local custom images, fonts, and `.aether` backups locally.
- **`sidePanel`**: Required to render the native Chrome Side Panel studio (`Alt+F` / toolbar icon).
- **`contextMenus`**: Required for the FACEIT page context menu item and optional Pinterest right-click import.
- **Host permissions (`https://*.faceit.com/*`, `https://*.faceit-cdn.net/*`)**: Used to apply visual styling on FACEIT and to read public FACEIT stylesheets cookie-free (`credentials: 'omit'`) for surface and button mirroring.
- **Optional host permissions (`https://*.pinterest.com/*`, `https://*.pinterest.ru/*`, `https://pin.it/*`, `https://*.pinimg.com/*`)**: Requested **only** when you explicitly enable Pinterest integration or paste a Pinterest URL to import a backdrop. You can revoke this permission at any time in the extension settings popover or in `chrome://extensions`.

### 4. Third-Party Services
When you explicitly choose to import an image from a URL or via the optional Pinterest integration, your browser makes a direct request from the extension Service Worker to that image host solely to download and cache the image locally.

### 5. Contact
For privacy questions or data inquiries, contact the author: [https://t.me/malstach](https://t.me/malstach).

---

## Русский

### 1. Отсутствие телеметрии и сбора данных
Расширение **Aether for FACEIT** **не собирает, не отслеживает и не передаёт** никакие персональные данные, историю браузера, данные аккаунта FACEIT или аналитику использования.
- **0 систем аналитики и трекеров**.
- **0 удалённых скриптов** и **0 собственных серверов**.

### 2. Локальное хранение в браузере
Все настройки темы, пользовательские пресеты, правила скрытия блоков, шрифты, изображения и локальные видео-обои хранятся **исключительно локально** в вашем браузере (`chrome.storage.local` и IndexedDB `AetherVideoDB`).

### 3. Минимальные разрешения и опциональный Pinterest
- Доступ к `faceit.com` и `faceit-cdn.net` используется для отрисовки темы и чтения публичных CSS-файлов FACEIT без cookies (`credentials: 'omit'`).
- Доступ к доменам Pinterest (`optional_host_permissions`) отключён по умолчанию и запрашивается **только** по вашему явному действию (тумблер в настройках или загрузка ссылки Pinterest). Его можно отозвать в любой момент.

### 4. Контакт
По любым вопросам: [https://t.me/malstach](https://t.me/malstach).
