# User Guide

![Furcadia Native Client main window](https://raw.githubusercontent.com/morganlowe/native-furcadia/main/mockups/demo-chat-screenshot-reference-v3.png)

---

## Dream Window & Exploration

Furcadia Native Client renders dreams natively with support for `Fox5`, `FSHX`, `FSH`, and `FR01` archives and map formats `V01.40` and `V01.50`.

- **View Range:** Toggle between **1x default Furcadia view range** or zoomed exploration.
- **Dream Window Skins:** Choose between `Classic Purple`, `DragonHoard`, `KitterMagic`, and `FerianWylde`, or allow dream-provided skins in Settings.
- **Dream Navigation:** Travel using main map shortcuts, `furc://` Dream URLs, and the **Saved Dreams** list alongside Pounce so favorite maps stay one click away.
- **Dream Downloads & Reconnect:** Entering a dream with custom patches shows an in-game download progress screen (with large-dream timeout protection). Reconnecting in-game resets dream state cleanly and keeps chat pinned to the bottom.
- **Digo Sidebar Controls:** Quick access to wings, toggles, costumes, and Digo abilities.
- **Sound & Music:** Built-in toggles for dream music (`Ctrl+O`) and sound effects (`Ctrl+P`).

---

## Chat, Whispers & Roleplay Tools

- **Character-Colored Names & Channel Formatting:** Clean formatting across Main Chat and whispers, with automatic **blue highlighting for `[bracketed text]`** so OOC tags and RP notes stand out at a glance.
- **Click Names in Chat:** **Left-click** a player's name in chat to look at them; **right-click** to open their player menu.
- **Inline Furcadia Smileys:** Smiley codes render inline as Furcadia sprites in chat, player lists, Pounce rows, and the smiley picker.
- **Whisper Tabs & Detached Windows:** Dedicated whisper tabs appear alongside Main Chat. Tab highlights use **light blue** for the active tab and **yellow** for unread activity. You can drag-to-reorder tabs or pop whispers out into dockable/detached windows.
- **Rich Text & RP Utilities:**
  - **Bold**, **Italic**, and **Underline** formatting buttons (and `Shift+Ctrl+B/I/U` shortcuts)
  - Clickable link builder (`https://` and `furc://`)
  - Configurable dice roller (`1d20`, `1d100`, etc.)
  - Built-in spell checker and autocorrect
  - Interactive `F1` Help & Hotkeys window (with one-click Live Beekin Help)

---

## Player Card: Cookies, Gifts & Secure Trading

Clicking or looking at a player opens their **Player Card** with their portrait, description, and quick actions:

- **Direct Actions:** `Whisper`, `Join`, `Summon`, `Follow`, `+Pounce / -Pounce`, and `Ignore / Unignore`.

### Cookie Menu

Send and bake cookies straight from a player's card without typing raw wire prefixes:

- `Make Cookie`
- `Give Cookie`
- `Make Secret Cookie`
- `Give Secret Cookie`

Active and bank cookie counts are tracked per character tab and preserved across alt switches without producing stray `info` output.

### Gift Menu

Send `Give Item`, roses, bouquets, bracelets, snugs, and other gift items directly to the looked-at player.

### Secure Trade Menu

Initiate and complete Furcadia Secure Trades right from the other character's card:

- `Start Trade` and `Trade Status`
- **`Add Common Item` dropdown:**
  - **Portraits:** Portrait Space (`portrait`), Animated Portrait (`animated-portrait`)
  - **Wings:** Classic Wings (`classicwings`), Butterfly Wings (`butterflywings`), Bat Wings (`batwings`), Prime Wings (`primewings`), Tri-Wings (`triwings`)
  - **Gifts & Desctags:** Kitterdust (`kitterdust`), Bouquet (`bouquet`), Red/Black/White/Purple/Yellow Rose (`red-rose`, `black-rose`, `white-rose`, `purple-rose`, `yellow-rose`), Flaming Sword (`flaming-sword`), Sword (`sword`), Magic Wand (`magic-wand`), Snug (`snug`), Friendship Bracelet (`friendship-bracelet`), Candy Cane (`candy-cane`), Valentine (`valentine`), Fancy Valentine (`valentine-fancy`)
- **Inline `Item` `+Add` / `-Rem`:** Add or remove any custom item or currency (for example, `GD 50`).
- **Inline `Reason` `Set`:** Set a trade reason cleanly without embedded newlines.
- **Finish or Cancel:** `Accept Trade`, `Reject Trade`, and `End Trade`.

> **Smart Command Routing:** `trade-*`, `gift-*`, `give-*`, `discard-*`, and cookie commands are automatically routed with Furcadia's speech (`"`) wire prefix whether entered in Main Chat, Whisper tabs, detached whisper windows, `/cmd`, `` `cmd ``, or player menus — without interfering with ordinary whispers like `"give me a minute"`.

---

## Pounce, Notifications & System Tray

- **Real-Time Pounce Watchlist:** Monitor friends' online/offline status, jump to whisper or look, dock or detach the Pounce window, and import existing Pounce lists (`pounce.txt` / `online.ini`).
- **Saved Dreams Panel:** Keep your favorite dream URLs organized right alongside Pounce.
- **Desktop Notifications & Mention Alerts:** Trigger alerts on whispers, Pounce events, and name/nickname mentions (with global and per-character word-boundary matching so short nicknames like `"Aur"` don't false-trigger on `"taur"` or `"aura"`).
- **Taskbar & System Tray:**
  - Taskbar flashing on whispers/mentions and optional Main Chat activity.
  - On Linux (KDE Plasma, GNOME AppIndicator, Waybar, XFCE, etc.), native Freedesktop/KDE `org.kde.StatusNotifierItem` integration over D-Bus via `zbus` (no GTK or `libappindicator` dependency), including unread alert badge blinking and minimize/close-to-tray options.
- **In-Client News:** Check Furcadia news directly inside the client.

---

**Next:** [Keyboard Shortcuts & Commands](Keyboard-Shortcuts-and-Commands)
