# Settings & Customization

The dedicated **Settings** tab lets you customize appearance, colors, animations, notifications, logging, cloud folder sync, cached downloads, and Windows/Wine asset imports.

---

## Appearance & Colors

![Settings — Skins, fonts, portrait sizing, and live-preview chat/tab/window color pickers](https://raw.githubusercontent.com/morganlowe/native-furcadia/main/mockups/settings-appearance-colors.png)

- **Dream Window Skins:** Choose from `Classic Purple`, `DragonHoard`, `KitterMagic`, and `FerianWylde`, plus toggle **Allow Dream Skins**.
- **Typography & Portraits:** Pick your UI font family, adjust UI and chat font sizes separately, and configure portrait display size.
- **Full Color Customization:**
  - Live preview with opaque RGB color pickers and one-click resets
  - Customize **regular chat**, **`[bracket text]`**, **your speech**, **emotes**, **whispers/trade**, **emits/links**, **shouts**, **dice rolls**, **system/warnings/errors**, and **typed input**
  - Customize **active**, **unread**, and **inactive** tab colors (defaults: active = light blue, unread = yellow)
  - Enable **Custom UI background / panels / accent** colors to override theme defaults
  - Color profiles sync alongside your per-device preferences when Cloud Folder Sync is enabled

---

## Behavior, Audio & Notifications

![Settings — Animations, whisper and dice behavior, audio, mention alerts, taskbar flash, and system tray options](https://raw.githubusercontent.com/morganlowe/native-furcadia/main/mockups/settings-behavior-alerts.png)

- **Dream & View Options:** Animation speed (`Full` / `Half` / `Off`), show avatar name labels, 1x default view range toggle, and debug packet visibility.
- **Chat, Whispers & Dice:**
  - Automatically open a whisper tab on incoming whispers
  - Route `:emotes` in active whisper tabs as whisper emotes
  - Built-in spell check & autocorrect
  - Configurable default dice roll expression (e.g., `1d20`, `1d100`)
- **Audio:** Independent toggles for sound effects and dream music.
- **Alerts & Mentions:**
  - Desktop notifications for whispers, Pounce online alerts, and mentions (with an option to notify only when the window is unfocused)
  - Global **mention nicknames** plus **per-character mention nicknames** (word-boundary matched, case-insensitive)
  - Taskbar flash on messages and optional taskbar flash on Main Chat
- **Window & System Tray:**
  - Minimize to tray / close to tray
  - Linux system tray attention blinking & unread badge
  - Automatic GitHub release update check on startup

---

## Logs, Cloud Sync & Cached Downloads

![Settings — Shared/per-character log retention, Nextcloud/Drive/Dropbox folder sync, avatar/dream cache manager, and Windows importer](https://raw.githubusercontent.com/morganlowe/native-furcadia/main/mockups/settings-logs-sync-cache.png)

- **Logging & Retention:** Toggle chat and whisper logging, switch between **Shared (Furcadia-style)** and **Per-character** log folders, and set log retention in days. See [Importing & Cloud Sync](Importing-and-Cloud-Sync) for details.
- **Cached Downloads Manager:**
  - Inspect disk usage for cached avatars, species, patches, and dreams.
  - Click **Download Default Assets** to fetch or refresh Furcadia's default species, patches, maps, DragonSpeak scripts, music, and client sounds.
  - Flush or re-download cached **avatars**, **dreams**, or **all downloads** with one click if downloaded files ever become stale or corrupted.

---

## Local File & Directory Locations

| Data | Linux / macOS Path | Windows Path |
| --- | --- | --- |
| **Config (`config.ini`)** | `~/.config/furcadia-native/config.ini` | `%APPDATA%\furcadia-native\config.ini` |
| **Asset, Dream, Species & Patch Cache** | `~/.local/share/furcadia-client/` *(or `$XDG_DATA_HOME/furcadia-client/`)* | `%LOCALAPPDATA%\furcadia-client\` |
| **Chat & Whisper Logs (local)** | `~/.local/share/furcadia-native/logs/` *(or `$XDG_DATA_HOME/furcadia-native/logs/`)* | `%LOCALAPPDATA%\furcadia-native\logs\` |

Inside the cache directory (`furcadia-client/`):

- `assets/` — Imported or bundled local Furcadia assets (`maps/`, `patches/default/`, `patches/legacy/`)
- `dreams/` — Cached downloaded dreams
- `species/` — Cached species and dynamic Digo avatar archives (`species/common/` for stock `speciesN.fox` / `localN.fox`)
- `patches/` — Cached stock world patches (`patches/modern/` and `patches/legacy/`)

---

**Next:** [Importing & Cloud Sync](Importing-and-Cloud-Sync)
