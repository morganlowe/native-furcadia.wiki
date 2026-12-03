# Keyboard Shortcuts & Commands

---

## GUI Keyboard Shortcuts

> **macOS note:** Use `Cmd` in place of `Ctrl` where applicable.

### Movement & Posture

| Shortcut | Action |
| --- | --- |
| `Arrow keys` / `Numpad 1, 3, 7, 9` | Move (when chat input is not capturing arrows; `Home`/`PageUp`/`End`/`PageDown` also map to `7`/`9`/`1`/`3` when unfocused) |
| `Shift+Left` / `Shift+Right` or `Ctrl+Left` / `Ctrl+Right` or `Insert` / `Delete` | Rotate character (`<` / `>`) |
| `Ctrl+L` | Cycle posture (`Stand` → `Sit` → `Lie Down`) |
| `F2` / `Ctrl+G` | Pick up / Drop item (`get`) |
| `F3` / `Ctrl+U` | Use held item |
| `Tab` | Toggle avatar name labels |

### Chat, Formatting & Recall

| Shortcut | Action |
| --- | --- |
| `Shift+Ctrl+B` | Insert Bold tag (`<b></b>`) |
| `Shift+Ctrl+I` | Insert Italic tag (`<i></i>`) |
| `Shift+Ctrl+U` | Insert Underline tag (`<u></u>`) |
| `Ctrl+1` … `Ctrl+0` | Insert emoticons `#SA` … `#SJ` |
| `Shift+Ctrl+1` … `Shift+Ctrl+5` | Insert emoticons `#SK` … `#SO` |
| `Ctrl+I` | Recall last sent message |
| `Ctrl+J` | Recall last whisper target |
| `Ctrl+K` | Recall last received whisper |
| `Ctrl+B` | Go back (`goback`) |
| `F5` / `F6` | Scroll chat up / down |
| `F8` / `Ctrl+R` | Open last posted link |
| `Esc` | Clear chat input |

### Audio, Views & System

| Shortcut | Action |
| --- | --- |
| `F1` / `Ctrl+Z` *(when not typing)* | Open / close **Furcadia Help & Hotkeys** |
| `F4` | Run `who` |
| `F11` | Cycle animation speed (`Full` / `Half` / `Off`) |
| `Ctrl+P` | Toggle sound effects |
| `Ctrl+O` | Toggle dream music |
| `Ctrl+Y` | Test / re-initialize sound |
| `Ctrl+N` | Reload dream patches |
| `Ctrl+D` | Switch chat / whisper tab |
| `Ctrl+W` | Close active tab |
| `Ctrl+F` | Open font picker |

---

## Chat Box & Wire Commands

The GUI chat box routes standard Furcadia text, emotes, whispers, channels, and server commands automatically — whether you are typing in Main Chat, a Whisper tab, or a detached whisper window.

### Speech, Emotes & Whispers

| Input | Behavior |
| --- | --- |
| `Hello there!` | Speak in Main Chat (or whisper the active peer when typed inside a Whisper tab) |
| `:waves!` | Send an emote (routes as a whisper emote if typed in a Whisper tab and **whisper emotes** is enabled) |
| `/"Furre Name" message` | Quoted whisper (opens or focuses the whisper tab for `Furre Name`) |
| `/wh Name message` or `/w Name message` | Whisper `Name` |
| `/Name message` | Furcadia shorthand whisper (`/` followed by a player name and message) |
| `/%Name message` | Exact-name whisper |
| `/%%Name message` | Send an offline message |
| `=talz`, `=news`, `=fun`, … | Send to a Furcadia channel |

### Slash & Bare Server Commands

Common commands recognized cleanly in the chat box (either bare or prefixed with `/`):

| Command | Behavior |
| --- | --- |
| `ignore <furre>` / `/ignore <furre>` | Toggle ignore on a player; multi-word names are automatically sent with the wire `\|` separator (`ignore Their\|Name`) |
| `ignore off` / `list ignores` | Clear all ignores / list active ignores |
| `/who`, `/glook <name>`, `/onln <name>` | Player list, look up profile/description, or online check |
| `whisperson`, `whispersoff`, `afk`, `unafk` | Toggle whispers or AFK status |
| `dreamurl`, `desctags`, `liedown`, `listgroups`, `listf` | Dream URL, desctags, posture, and list commands |
| `banish`, `tempbanish`, `banish-off`, `banish-list` | Dream moderation commands |
| `/summon`, `/join`, `/lead`, `/follow`, `/desc`, `/chdesc`, `/roll`, `/help`, `/fdl` | Standard Furcadia player and dream commands |
| `` `cmd `` or `/raw cmd` | Send a raw protocol command |

### Speech-Prefixed Commands (`"`)

Furcadia processes Trade, Gift, and Cookie commands as speech-hook commands prefixed with `"` on the wire. The client automatically adds the `"` wire prefix when you run any of these via player menus, `/cmd`, `` `cmd ``, or `command://` links — and also recognizes the hyphenated forms bare even inside Whisper tabs (without breaking normal English whispers such as `"give me a minute"`):

- **Cookies:** `make-cookie`, `give-cookie`, `make-secret`, `secret-cookie`, `eat-cookie`, `munch-cookie`, `buy-cookie`, `cookies-on`, `cookies-off`, `cookies-accept`, `cookies-reject`
- **Trade & Gifts:** `trade-*`, `gift-*`, `give-*`, `discard-*` (plus `give` when invoked via `/give`, `` `give ``, or player menus)

---

**Next:** [Settings & Customization](Settings-and-Customization)
