# Importing & Cloud Sync

Importing is completely optional — Furcadia Native Client works standalone on a fresh install and downloads public game assets automatically. If you already have a Windows or Wine installation or want to keep logs and preferences synchronized across multiple computers, the client supports both out of the box.

---

## Windows & Wine Importer

Open **Settings → Logs** (scroll to the Windows Importer section) to detect or browse to an existing Furcadia installation.

### Automatically Discovered Locations

Without needing to hunt through hidden folders, the importer checks common Windows and Wine paths, including:

- `~/Documents/Furcadia`, `~/My Documents/Furcadia`, `~/OneDrive/Documents/Furcadia`, `~/Furcadia`
- `~/.wine/drive_c/Program Files/Furcadia` and `~/.wine/drive_c/Program Files (x86)/Furcadia`
- `~/.wine/drive_c/users/<user>/Documents/Furcadia` and `AppData/Local/Dragon's Eye Productions`
- Windows `%LOCALAPPDATA%\Dragon's Eye Productions` and `%APPDATA%\Dragon's Eye Productions`
- Any custom folder you select manually

### What Gets Imported

- **Game Assets:** `maps/`, `patches/default/`, and `patches/legacy/` (including portraits and `palette.act`)
- **Pounce Watchlists:** Parses `pounce.txt` and `online.ini` formats
- **Character `.ini` Profiles:** Character names, descriptions, and color codes
- **Chat Logs:** Existing local chat logs copied into your active logs folder

---

## Chat & Whisper Logging

- **Shared Mode (Default, Furcadia-style):** Stores all characters' logs in one shared folder:
  - Daily chat: `<logs_dir>/YYYY-MM-DD.txt`
  - Whispers: `<logs_dir>/whispers/<peer_shortname>.txt`
- **Per-Character Mode (Optional):** Stores logs separately per logged-in character:
  - Daily chat: `<logs_dir>/<character>/YYYY-MM-DD.txt`
  - Whispers: `<logs_dir>/<character>/whispers/<peer>.txt`
- **In-Client Log Viewer:** Search across dates, characters, and whisper peers right inside the client, with configurable log retention in days.

---

## Cloud Folder Sync (Nextcloud, Google Drive, Dropbox, etc.)

Sync your preferences and logs between computers using any folder-sync tool you already run — **Nextcloud**, **Google Drive for desktop**, **Dropbox**, **Syncthing**, or similar — with no third-party account linking inside the client.

### Setup Steps

1. Create or pick a dedicated folder inside your sync client's local folder (for example, `~/Nextcloud/Furcadia Native Sync/`).
2. In Furcadia Native Client, open **Settings → Logs**, select that folder, and click **Use Folder**.
3. Repeat on each computer using the same synced folder.
4. When switching machines, let your sync client finish syncing before launching Furcadia Native Client (and restart the client after connecting if needed so it loads the newest shared preferences).

### Synced Folder Layout

To avoid file-sync conflicts when multiple machines are online, each computer writes to its own device-scoped files:

```text
<sync_folder>/
├── settings-<device-id>.ini
└── logs/
    └── <device-id>/
        ├── YYYY-MM-DD.txt
        └── whispers/
            └── <peer_shortname>.txt
```

The in-client Log Viewer automatically merges logs across all `<device-id>` subdirectories so you see one unified history.

### Privacy & Security Note

Your **account email, saved passwords, and auto-login settings** are **never** written to the cloud sync folder. They remain strictly in each computer's local `config.ini` (created atomically with `0600` permissions on Unix-like systems).

---

**Next:** [Command-Line Client](Command-Line-Client)
