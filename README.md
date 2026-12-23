# UHC ASCII Wallpapers for Antigravity

> **UHC Edition** — кастомная сборка от **UHC** на базе открытого проекта [erlttt0/antigravity-ascii-wallpapers](https://github.com/erlttt0/antigravity-ascii-wallpapers) (MIT License) с **12 новыми детализированными космическими сценами**, обновлённым брендингом UHC и полными туториалами на русском и английском языках.

Live, animated backgrounds for the [Antigravity](https://antigravity.google) desktop app, drawn entirely in text characters. 122 themes (including your own image or video upload), a searchable sidebar picker, a conversation dial, and nothing leaves your machine.

> Unofficial community mod. Not affiliated with or endorsed by Google. It patches your local copy of the app (with a verified backup), so use it at your own risk.

---

## Новые космические сцены UHC (12 шт.)

Все сцены находятся в разделе **Space & Sci-Fi** и поддерживают режимы глифов (**ASCII / Braille / Blocks / Katakana**), плотность сетки и реакцию на работу агентов:

| Тема | Команда | Описание |
|---|---|---|
| **Milky Way** | `/theme milkyway` | Диагональный Млечный Путь с золотистым ядром, пылевыми рукавами Великого Провала, H-II туманностями и метеорами |
| **Relativistic Quasar** | `/theme quasar` | Квазар с чёрной дырой, фотонным кольцом, доплеровским аккреционным диском и двумя спиральными джетами |
| **Crab Pulsar** | `/theme pulsar` | Вращающийся пульсар с двумя лучами-маяками, силовыми линиями магнитного диполя и остатком сверхновой |
| **Pillars of Creation** | `/theme pillars` | «Столпы Творения» (туманность Орла) с фотоионизированной каймой и молодыми звёздами |
| **Binary Black Holes** | `/theme binarybh` | Двойная чёрная дыра с плазменным мостом и спиральными гравитационными волнами |
| **Supernova Shockwave** | `/theme supernova` | Взрыв сверхновой с двойной ударной волной, волокнами Рэлея–Тейлора и разлетающимися искрами |
| **Dyson Sphere** | `/theme dyson` | Сфера Дайсона с 3D-кольцами, гексагональными мегапанелями и объёмными лучами звезды |
| **Interstellar Wormhole** | `/theme wormhole` | Сферическая кротовая нора с двойным кольцом Эйнштейна и рефракцией чужой галактики внутри |
| **Colliding Galaxies** | `/theme colliding` | Столкновение двух спиральных галактик с приливными хвостами и вспышками звездообразования |
| **Great Comet** | `/theme comet` | Комета с бирюзовым ионным и золотистым пылевым хвостами на фоне метеорного потока Персеид |
| **Ringed Exoplanet** | `/theme exoplanet` | Восход звезды над гигантской экзопланетой с ледяными кольцами и тенью планеты |
| **Asteroid Belt 3D** | `/theme asteroids` | Пояс из 22 вращающихся объёмных астероидов в 3 слоях параллакса |

---

## Быстрый туториал по установке (RU)

### Требования
- **Node.js 18+** ([nodejs.org](https://nodejs.org))
- Установленный **Antigravity** (Windows, Linux или неподписанная сборка macOS)

### 1. Установка в одну команду

**Полностью закройте Antigravity** (включая значок в трее), затем выполните:

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.ps1 | iex
```

**Linux / macOS:**
```bash
curl -fsSL https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.sh | bash
```

### 2. Ручная установка из исходников

1. Скачайте репозиторий (**Code → Download ZIP**) или выполните `git clone https://github.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc.git`.
2. Полностью закройте Antigravity (включая трей).
3. Откройте терминал в папке проекта и запустите:
   ```powershell
   # Windows (PowerShell)
   node .\manage-wallpapers.cjs install
   ```
   ```bash
   # Linux / macOS
   node manage-wallpapers.cjs install
   ```
4. Снова откройте Antigravity.

### 3. Горячие клавиши и управление
- **Ctrl+Alt+W** (macOS: **Cmd+Option+W**) или кнопка **UHC Themes** — открыть панель выбора тем.
- **Alt+Shift+S** — открыть настройки **UHC Wallpapers & Extras** (глифы, плотность, яркость, свой фон, Acrylic Glass, обновления).
- **Alt+Shift+W** — переключить ширину чата (`Normal / Wide / Full`).
- **Alt+Shift+C** — минималистичный стартовый экран.
- Команды прямо в чате: `/theme milkyway`, `/theme quasar`, `/theme random`, `/theme off`.

### 4. Удаление и откат
Полностью закройте Antigravity и выполните:
```powershell
# Windows (PowerShell)
$env:ASCII_WALLPAPERS_ACTION = "uninstall"; irm https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.ps1 | iex
```
```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.sh | bash -s -- uninstall
```
Либо локально: `node manage-wallpapers.cjs restore`.

---

## Туториал: как добавить свои ASCII-обои (для разработчиков)

1. В `wallpaper-scenes.js` добавьте новый объект сцены внутри `SCENES` с полями `pal` (палитра до 15 цветов), `bg(g, w, h)` (градиент и свечение фона), опциональным `pre(t, A)` (предрасчёт частиц на кадр) и `f(x, y, t, A, o, i, j)` (расчёт яркости `o.v`, цвета `o.c`, заливки `o.t` и глифа `o.g`).
2. В `ascii-wallpapers.js` добавьте описание темы в массив `themes`, укажите категорию в `THEME_CAT_MAP` и теги поиска в `THEME_TAGS`.
3. В `wallpapers-main.js` добавьте `id` новой темы в `THEMES` (чтобы выбранная тема сохранялась между перезапусками).
4. Проверьте сборку без изменения файлов приложения:
   ```bash
   node manage-wallpapers.cjs verify
   node tests/manage-wallpapers.test.cjs
   ```

---

## Features

- **122 live themes**: 29 light and 93 dark, including **Your background** (upload your own PNG, JPEG, WebP, GIF, MP4 or WebM, shown as live coloured ASCII or a dimmed picture with app colours extracted automatically). The original set (Cloud Drift, Aurora, Honu Lagoon, Koi Pond, Jellyfish, Paper Boats, Sakura, Fireflies, Moonlit, Ember Dunes, Night Rain, Snowfall, Sky Lanterns, Windy Meadow, Spiral Galaxy, Bamboo Grove, Digital Rain, Morning Tide, Autumn Leaves, Alpine Dawn, Retro Sunset, Lava Lamp, Starry Catnap, Supercell, Black Smokers, Candlelight, Neon Alley, Black Hole, Volcano, Swirling Night, Radar Scope, Ice Giant, Kelp Forest, Signal Glitch, Peacock Feathers, Blueprint, Stained Glass, Ink Wash, Ice Cave, Hot Air Balloons, Coral Reef, Pop Art, Paper Cranes, Matcha, Desert Oasis, Lavender Fields, Windmills, Island Palms, Moire, Zen Garden, Winter Cabin, Christmas Eve and Santa's Sleigh) plus the 56 Extras themes, including the whole Solar System, illustrated scenes, quiet Minimal & Glass themes and two audio-reactive equalizers: Cyber Synthwave, Emerald Matrix, Biolum Waves, Midnight Torii, Hyper Plasma, Frozen Crystal, Ember Hearth, Deep Nebula, Matcha Steam, Tunnel Warp, Obsidian Peaks, Tokyo Rain, Dark Cherry, Velvet Black, Neon Equalizer, Forest Pulse EQ, Acrylic Glass, Velvet Midnight, Smoked Gold, Midnight Sage, Velvet Rose, Espresso Cream, Nord Frost, Copper Dusk, Kyoto Washi, Lilac Haze, Electric Cobalt, Stormy Lighthouse, Orbital Horizon, Pine Campfire, Abyssal Whale, Midnight Express, Floating Islands, Moonlit Pagoda, Manta Reef, Red Arch Bridge, Blade Runner 2049, Sunset Windmills, Winter Cabin, Deep Submarine, Velvet Emerald, Red Code, Solar Corona, Cyber Hex Grid, Ivory Minimal, Weeping Sunset, Full Solar System, Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune, Antigravity Core, Milky Way, Relativistic Quasar, Crab Pulsar, Pillars of Creation, Binary Black Holes, Supernova Shockwave, Dyson Sphere, Interstellar Wormhole, Colliding Galaxies, Great Comet, Ringed Exoplanet and Asteroid Belt 3D.
- **Sidebar picker**: themes open in a panel docked to the right, with live previews, names, Shuffle and **All / Dark / Light / Minimal** tabs. Themes are grouped into collapsible sections (Scenes, Solar System, Sea & Ocean, Nature, Space & Sci-Fi, Abstract & EQ, Minimal & Glass), and search matches names and tags, so `planet`, `glass`, `audio` or `japan` all work. Arrow keys move through the grid.
- **Whole-app theming (or wallpaper-only)**: the sidebar, side panel, menus, composer, outer title bar and Windows caption buttons are recolored to match each scene, or uncheck **Settings → Theme app** to keep Antigravity's stock UI chrome.
- **Animated model intelligence slider**: replaces the composer model picker with a magnetic, spring-snapping effort slider (`Light` → `Medium` → `High` → `Extra High` → `Ultra`) featuring streaming sparkles, a confetti burst, and a radial ASCII shockwave in the background on max effort. Matches your active wallpaper theme and Antigravity's font automatically, and can be toggled under **Settings → Model slider**.
- **Three ways to open or switch**: click **Themes** in the top right, press **Ctrl+Alt+W** (or **Cmd+Option+W** on macOS), or type `/theme` in the composer (including direct commands like `/theme catnap`, `/theme random` or `/theme off`).
- **Controls**: Pause freezes the animation, Settings sets intensity, glyph style (**ASCII**, **Braille**, **Blocks**, **Katakana**) and grid density (**Fine**, **Normal**, **Chunky**), and Off restores the stock look instantly.
- **Reacts to your agents & slider**: the scene speeds up and brightens while agents are running, with scene-specific touches (Catnap's ear twitches and tail swishes, Digital Rain adds streams, Aurora flares, Koi and Fireflies liven up). When an agent finishes (or when you select max effort on the slider), a ripple spreads out from the composer. If the window was hidden at the time, the ripple plays when you come back. Turn agent reactivity off under **Settings → React to agents**.
- **Conversation dial**: when the sidebar is hidden, hover the left edge of the window and your recent conversations fan out along a dial at your cursor. A needle follows the one you point at, nearby titles come into focus, the knob on the edge starts a new chat, scrolling pages through older ones, and **Recent / Oldest / A–Z** under the list changes the order (it remembers your choice). It uses your theme's colours and can be turned off in the settings panel.
- **One settings window (Alt+Shift+S)**: every option lives in a single window styled like Antigravity's own Settings, with search and pages for Wallpaper, Your background, Appearance, Conversations, Models & quota, Glass & audio and Updates. Open it with **Alt+Shift+S**, the **Settings** button in Themes, or **Settings** under the conversation dial. It covers custom image/video uploads (ASCII or Picture with dim slider and automatic palette extraction), the clean start screen, hiding the Antigravity logo on new chats, chat width (**Normal / Wide / Full**, or cycle with **Alt+Shift+W**), background fade, chat text size, Acrylic Glass tint, equalizer sensitivity and silence delay, and the dial and its order.
- **Clean start screen (Alt+Shift+C)**: hides the greeting, starter suggestions and project bar on new chats, keeping the logo and composer where they are.
- **Acrylic Glass and audio-reactive equalizers (Windows)**: the Acrylic Glass theme, featured at the top of the Themes picker, makes Antigravity see-through so your desktop shows behind it as Windows 11 acrylic glass (pick its tint under **Settings → Glass & audio**), and the equalizer themes move with whatever is playing on your PC. Both use a tiny helper that Antigravity compiles on first use with the C# compiler built into Windows, so no executables are downloaded.
- **Model quota on screen**: the title bar shows your remaining model quota. When the title bar is crowded (for example with many side-panel tabs) it shrinks to just the rings, and Themes to its icon. Click it to see every model group with its percentage and time until reset. It refreshes every minute and after each agent finishes. Turn it off under **Settings → Show quota**.
- **Automatic mod updates**: checks [`version.json`](version.json) on startup and every 6 hours, syntax-verifies new releases in the background, and shows an **Update & Restart** banner inside **Themes** (or applies cleanly when you quit Antigravity). Turn it off under **Settings → Auto-update**.
- **Stays out of the way**: the background sits behind your text and the composer stays fully interactive. Rendering pauses while the window is hidden, runs at a steady 30 fps while you are using Antigravity, slows to 10 fps while it is in the background, and never lets a heavy scene take more than about a third of one CPU core. Reduced-motion settings are respected.
- **Private**: your themes, prompts, and conversations never leave your machine. The conversation dial reads titles from Antigravity's own sidebar or its local `~/.gemini/antigravity` folder, and the equalizers only listen to your PC's audio output while an equalizer theme is active, on your machine. The quota meter only asks Antigravity's own local server (`127.0.0.1`), and the only external request is checking `raw.githubusercontent.com` for mod updates when **Settings → Auto-update** is enabled. Your preferences are saved locally in `%APPDATA%\Antigravity\ascii-wallpapers-preferences.json` on Windows, `~/Library/Application Support/Antigravity/ascii-wallpapers-preferences.json` on macOS, or `~/.config/Antigravity/ascii-wallpapers-preferences.json` on Linux.

| | | |
|---|---|---|
| ![Aurora](assets/aurora.jpg) | ![Ember Dunes](assets/dunes.jpg) | ![Koi Pond](assets/koi.jpg) |
| ![Sakura](assets/sakura.jpg) | ![Night Rain](assets/rain.jpg) | ![Retro Sunset](assets/retro.jpg) |

## Requirements

- Linux, macOS, or Windows, with Antigravity installed in a default location (`/opt/Antigravity` or `/usr/share/antigravity` on Linux, `/Applications/Antigravity.app` on macOS, `%LOCALAPPDATA%\Programs\antigravity` or `%ProgramFiles%\Antigravity` on Windows), or passed as an argument / `ANTIGRAVITY_APP_PATH`.
- [Node.js](https://nodejs.org) 18 or newer.

Signed macOS builds of Antigravity cannot use this mod. Replacing an archive inside the signed app breaks macOS signature verification. If an earlier install caused a “damaged” warning, follow [Uninstall](#uninstall) below.

Versions **2.29.0** and **2.28.2** were inspected by hand. Other versions are checked automatically before anything is changed (see [Safety checks](#safety-checks)), and the installer refuses any build that fails them.

## Install

### Quick install (recommended)

Close Antigravity completely, then run one command in Terminal (macOS / Linux) or PowerShell (Windows):

**Linux (also works with unsigned macOS builds):**
```bash
curl -fsSL https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.sh | bash
```
*(Automatically retries with `sudo` if `/Applications` or `/opt` requires administrator privileges.)*

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.ps1 | iex
```

Reopen Antigravity and click **Themes** (or press **Cmd+Option+W** / **Ctrl+Alt+W**).

Other one-liner commands on macOS & Linux:
```bash
# Check status without changing anything
curl -fsSL https://raw.githubusercontent.com/erlttt0/antigravity-ascii-wallpapers/main/install.sh | bash -s -- status

# Dry-run archive rebuild verification
curl -fsSL https://raw.githubusercontent.com/erlttt0/antigravity-ascii-wallpapers/main/install.sh | bash -s -- verify

# Install to a custom Antigravity path
curl -fsSL https://raw.githubusercontent.com/erlttt0/antigravity-ascii-wallpapers/main/install.sh | bash -s -- install /path/to/Antigravity.app
```

### Manual install (from local clone or ZIP)

1. Download this repository (**Code → Download ZIP**) and extract it.
2. Close Antigravity completely.
3. Open Terminal (Linux or macOS) or PowerShell (Windows) in the extracted folder and run:

   **Linux / macOS:**
   ```bash
   ./install.sh
   # or directly:
   node manage-wallpapers.cjs install
   ```
   *(If installed in `/opt` or a protected `/Applications` directory, prefix with `sudo` when running `node` directly)*

   **Windows:**
   ```powershell
   .\install.ps1
   # or directly:
   node .\manage-wallpapers.cjs install
   ```

   *(Optional)* If Antigravity is installed in a non-standard location, pass the path directly:
   ```bash
   node manage-wallpapers.cjs install /path/to/Antigravity.app
   ```

4. Reopen Antigravity and click **Themes**.

To check that the archive rebuild works without changing anything, run `node manage-wallpapers.cjs verify` first. `node manage-wallpapers.cjs status` shows the detected app version, whether wallpapers are installed, and whether the build can be patched.

## Coming from the Antigravity Extras pack

The Extras pack is now part of this mod. Close Antigravity and run the normal install command: the installer notices the old Extras patch on top of an earlier install, starts again from its verified backup, and installs everything together. Afterwards you can delete the leftovers of the old pack: `app.asar.clean-start.backup` next to `app.asar`, and the `%APPDATA%\Antigravity\agy-extras` folder.

## After an Antigravity update

Updates replace the app archive, which removes the wallpapers. Close Antigravity and re-run the install command:

```bash
curl -fsSL https://raw.githubusercontent.com/erlttt0/antigravity-ascii-wallpapers/main/install.sh | bash
```

Or turn on **Auto-reinstall after Antigravity updates** in **Settings (`Alt+Shift+S`) → Updates** (off by default) to have a lightweight background check detect app updates and reinstall automatically once Antigravity closes.

The installer detects the new build, runs the safety checks, and keeps the old build's backup next to the new one as `app.asar.ascii-wallpapers.backup.<old version>-<timestamp>`. You can delete that file once the new version works.

## Uninstall

Close Antigravity completely, then run:

**macOS & Linux:**
```bash
curl -fsSL https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.sh | bash -s -- uninstall
```

**Windows (PowerShell):**
```powershell
$env:ASCII_WALLPAPERS_ACTION = "uninstall"; irm https://raw.githubusercontent.com/UnlockedMemory/antigravity-ascii-wallpapers-uhc/main/install.ps1 | iex
```

Or from a local folder: `node manage-wallpapers.cjs restore` (`uninstall` is an alias for `restore`). The original archive is kept next to the app as `app.asar.ascii-wallpapers.backup`. Restore checks hashes first and refuses to overwrite a newer app version.

On signed macOS builds, uninstall also removes the wallpaper backup and receipt files from the app bundle and verifies the restored code signature. If the backup is missing or verification fails, replace the app with a [fresh download from Google](https://antigravity.google/download).

## Safety checks

Before patching a build that wasn't inspected by hand, the installer requires all of the following and changes nothing if any fails:

- `package.json` names the app as Antigravity, with `dist/main.js` as its entry point.
- `dist/preload.js` and `dist/main.js` are packed in the archive and don't already contain the mod.
- The patched `dist/preload.js` and `dist/main.js` compile. This catches syntax or name clashes with the new app code. So does `dist/utils.js` when the Acrylic Glass window hook is applied.
- Electron's `EnableEmbeddedAsarIntegrityValidation` fuse is off. On macOS an unreadable fuse blocks installation; on Linux and Windows it produces a warning. If the fuse is on, an edited archive would stop the app from launching.

It also prints a note if an optional hook is missing. In that case only that feature stops working: saved preferences, title bar colors, agent reactivity, or the see-through Acrylic Glass window.

## How it works

The installer appends the wallpaper scripts to Antigravity's `dist/preload.js` and `dist/main.js` inside `app.asar`, makes the window start transparent in `dist/utils.js` (needed by Acrylic Glass), rebuilds the archive, and updates every integrity hash. It then re-verifies every packed file before replacing the archive. It runs through the app's existing isolated preload: Node integration and context isolation stay as shipped.

Agent reactivity uses the running-agent count that Antigravity already sends from the page to the main process for its tray menu (`agent:update-active-count`). The preload watches that call as it passes through. Apart from the conversation titles shown in the dial, it doesn't read the page or your conversations.

| File | Purpose |
|---|---|
| `wallpaper-scenes.js` | The 122 scene renderers (including custom image/video ASCII) |
| `ascii-wallpapers.js` | Theme definitions, picker UI, topbar/sidebar theming and quota bar |
| `model-slider.js` | Animated Shadow DOM model intelligence slider, plus the Extras: settings panel, clean start, conversation dial, acrylic and equalizer bridge, and the wallpaper frame budget |
| `wallpapers-main.js` | Saves preferences, handles `version.json` auto-updates, and runs the Extras' main-process side (acrylic glass, equalizer audio, conversation list) |
| `manage-wallpapers.cjs` | Install, verify, status and restore |
| `version.json` | Current mod version and release notes for auto-updates |

## Contributors

- **[NoelDeinhammer](https://github.com/NoelDeinhammer)** (`SplxtSmly.`) — Contributed 50+ new backgrounds and theme categorization (including audio-reactive Equalizer, Acrylic Glass transparent theme, and Solar System themes), plus the `Alt+Shift+S` Settings panel with chat width, clean start screen, chat background fade, chat text size, Acrylic color tinting, and the left-edge hover conversation dial.

## License

MIT. See [LICENSE](LICENSE).
