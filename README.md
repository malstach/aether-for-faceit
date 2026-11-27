# Aether for FACEIT

**Aether for FACEIT** is a zero-bundler Chrome Manifest V3 visual customization studio and optional match QoL extension for FACEIT.

Created by [malstach](https://t.me/malstach) — **All Rights Reserved**.

---

## Features

- **Adaptive Glass & Surface Engine**: Switch between **Classic** (matte), **Glass** (frosted), and **Liquid** (refractive glass) surfaces with automatic dark-surface detection and readability contrast protection.
- **6 Built-in WebGL2 Live Backdrops**: Original procedural GPU shaders (*Milky Way*, *Aurora Borealis*, *Cyber Rain*, *Sakura Twilight*, *Starfall Lake*, *Noir Mist*) that react to your accent palette.
- **Local Media & Steam Wallpaper Engine Import**: Use custom images, animated GIFs, local `.mp4` / `.webm` videos (stored locally in IndexedDB `AetherVideoDB`), or import video folders directly from Steam Wallpaper Engine (`431960`).
- **OKLCH Auto-Palette Sync**: Automatically extracts balanced Vibrant, Soft, Duotone, or Monochrome accent pairs and glass tints from any active image, video, or live scene.
- **10 x 7 x 5 Button Constructor**: Customize button styles, shapes, hover effects, glow intensity, and custom `PLAY` CTA text with live preview.
- **Clean Lobby & Element Picker**: Toggle 16 clutter-reduction rules and click any unwanted element on FACEIT to hide it permanently or hide only divider lines.
- **Chrome Side Panel + Shortcuts**: Native Chrome Side Panel studio toggled via toolbar icon or `Alt+F`, global `Ctrl+K` search across all 83 active parameters, RU/EN localization, and `.aether` / `.json` preset backup.
- **Extension Compatibility**: Built-in Matchroom Shield and deduplication support for **Repeek**, **FACEIT Vision**, and **CYBERSHOKE**.
- **WindowPower CS2 Energy Saving**: Automatically pauses WebGL2 shaders, canvas particles, and video playback when the browser window is hidden or minimized while playing CS2.
- **Optional Match QoL (Disabled by Default)**: Configurable Match Auto-Accept with delay & humanization, Watchdog audio/title alert, Auto-Party Accept, and Auto-Copy Server IP.

---

## Privacy & Permissions

- **100% Local**: Zero telemetry, zero analytics, zero remote servers. See [PRIVACY.md](PRIVACY.md).
- **Minimal Permissions**: Only `faceit.com` and `faceit-cdn.net` (cookie-free public CSS reading) are requested upfront.
- **Optional Pinterest Integration**: Pinterest domains (`optional_host_permissions`) are requested only when explicitly enabled by the user.

---

## Краткое описание (RU)

**Aether for FACEIT** — студия визуальной кастомизации FACEIT для Chrome (MV3):
- Три режима поверхностей: **Классика**, **Стекло** и **Жидкое стекло**.
- **6 авторских WebGL2-сцен** без сторонних ассетов + поддержка локальных GIF/MP4/WebM и импорта из **Steam Wallpaper Engine**.
- Автоподбор палитры **OKLCH** под любые обои, конструктор кнопок, загрузка своих шрифтов, пикер скрытия элементов и глобальный поиск `Ctrl+K` по 83 параметрам.
- Совместимость с **Repeek**, **FACEIT Vision** и **CYBERSHOKE**, энергосбережение **WindowPower** для CS2 и опциональные Match QoL инструменты (Auto-Accept, Watchdog, Auto-Copy IP).
- Полная приватность: 0 телеметрии и аналитики, все данные хранятся строго локально.

---

## Disclaimer & License

- **Unofficial community extension**, not affiliated with or endorsed by FACEIT Ltd.
- **Copyright (c) 2026 malstach ([https://t.me/malstach](https://t.me/malstach)). All Rights Reserved.**
- See [LICENSE](LICENSE) for full legal terms. Copying, modification, forks, or republishing to any extension store without prior written permission is strictly prohibited.
