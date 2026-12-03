# Getting Started

Furcadia Native Client runs standalone out of the box — no Wine and no existing Windows Furcadia install required.

---

## 1. First-Run Setup & Default Assets

On your very first launch, the client offers to download Furcadia's default public assets automatically:

- Stock species and avatar patches (`modern/` and `legacy/`)
- Default maps
- DragonSpeak scripts
- Dream music and client sound effects

The downloader is **bandwidth-capped**, **retry-limited**, and extracts **only runtime assets**. If you close the setup prompt early, any active download finishes cleanly in the background. You can also trigger or reset the default asset download at any time later under **Settings → Logs & Sync → Cached Downloads** (**Download Default Assets**).

> **Already play on Windows or Wine?** You can optionally import your existing maps, patches, portraits, Pounce list, character INIs, and chat logs at any time. See [Importing & Cloud Sync](Importing-and-Cloud-Sync).

---

## 2. Signing In

You can sign in using either:

- **Account Email & Password** — Fetches all characters registered to your Furcadia account and opens the **Character Select** screen.
- **Individual Character Name & Password** — Connects directly as that character.

### Credential Options & Local Security

- **Remember Email**, **Remember Password**, and **Auto-Login** are configurable from the login panel.
- Preferences and saved credentials are written locally to `config.ini` (`~/.config/furcadia-native/config.ini` on Linux/macOS or `%APPDATA%\furcadia-native\config.ini` on Windows).
- On Unix-like systems, `config.ini` is created atomically with owner-only (`0600`) permissions. Never share your `config.ini` file with others.
- Account credentials are used solely to authenticate with Furcadia and are **never** copied into cloud sync folders.

### Legacy TLS Notice

Furcadia's game server uses a legacy TLS 1.2 configuration (`@SECLEVEL=0`, 1024-bit DHE) and an expired/unverified certificate. Both `furc-gui` and `furc-cli` display a clear connection notice whenever certificate verification is bypassed for game-server compatibility.

---

## 3. Character Select Screen

When logging in with an account email, the Character Select screen displays every character on your account along with their real appearance **before you even enter a dream**:

- Species, gender, and fur/marking/outfit colors
- Costume or dynamic Digo avatar species
- Custom portrait (if cached or available) and saved description
- **`↻ Refresh`** button to re-fetch portraits and refresh cached character artwork on demand

Since `v3.0.2`, Character Select decodes the exact raw bytes returned by the account character list (including high-byte species such as Humans at `0x83`) and automatically repairs color codes previously damaged by a Windows-1252 → UTF-8 round trip.

---

## 4. Multi-Alt Character Tabs

You can keep multiple characters logged in simultaneously inside a single window:

- Open additional characters via the tab bar (`+`) to run multiple alts side by side.
- **Drag-to-reorder** character tabs and whisper tabs into your preferred order.
- **Active vs. unread highlights:** The active tab is highlighted in **light blue**, while tabs with unread messages highlight in **yellow**.
- **Per-character cookie tracking:** Active and bank cookie counts are tracked and preserved per character tab across switches.
- **Accidental close protection:** Closing the application while multiple character tabs are open prompts for confirmation so you don't drop active sessions by mistake.

---

**Next:** [User Guide](User-Guide)
