# Troubleshooting & FAQ

---

## Why does the client show a TLS / unverified certificate notice?

Furcadia's game server uses a legacy TLS 1.2 setup (including 1024-bit DHE parameters, `@SECLEVEL=0`) with an expired/unverified certificate. Modern OpenSSL defaults reject that handshake unless legacy parameters are enabled and certificate verification is bypassed for the game socket.

Both `furc-gui` and `furc-cli` display a clear connection notice when certificate verification is bypassed for game-server compatibility, and still refuse to send credentials if TLS cannot be established. External HTTP/HTTPS asset and release requests use standard TLS verification.

---

## Portraits, species, or dream tiles look wrong or won't load

Try these steps in order:

1. **On Character Select:** Click **`↻ Refresh`** to re-fetch account portraits and refresh cached character artwork.
2. **In-World:** Press **`Ctrl+N`** to reload dream patches.
3. **Reset Cached Downloads:** Open **Settings → Logs → Cached Downloads** and flush or re-download **avatars**, **dreams**, or **all downloads**, or click **Download Default Assets** to fetch a clean copy of Furcadia's stock patches and species.

---

## High-byte species (e.g., Humans) showed a placeholder letter or wrong avatar

Older builds that round-tripped account color codes through UTF-8 could corrupt high-byte species codes (such as Humans, species 96 / byte `0x83`).

Upgrade to **`v3.0.2` or newer**: Character Select now decodes the exact raw color bytes returned by the server, repairs previously corrupted codes when reading the account character list, and writes back the raw byte color code on login.

---

## macOS says the app is damaged or from an unidentified developer

Because the macOS `.dmg` is ad-hoc signed without an Apple Developer notarization certificate, macOS Gatekeeper may quarantine it on download. After dragging **Furcadia Native Client.app** into **Applications**, run:

```sh
xattr -dr com.apple.quarantine "/Applications/Furcadia Native Client.app"
```

> **macOS Testers Needed:** The macOS build is compiled in CI and still needs more hands-on testing on real Apple Silicon Macs. If you run into UI, font, audio, or filesystem issues on macOS, please open an issue!

---

## Linux system tray icon doesn't appear

On Linux, Furcadia Native Client registers a native Freedesktop/KDE `org.kde.StatusNotifierItem` with a `com.canonical.dbusmenu` menu over your session D-Bus (using `zbus`, with no GTK or `libappindicator` dependency):

- **KDE Plasma / Waybar / XFCE:** Supported natively when a StatusNotifier host is active.
- **GNOME:** GNOME Shell does not display StatusNotifier tray icons out of the box — install and enable the **AppIndicator and KStatusNotifierItem Support** GNOME extension.
- **Flatpak:** Ensure your session allows `org.kde.StatusNotifierWatcher` (already configured in `packaging/flatpak/io.github.morganlowe.FurcadiaNative.yml`).

---

## Typing `ignore` or `give` commands in a Whisper tab

- **`ignore <furre>`:** Supported directly in the chat box (bare or `/ignore <furre>`). Multi-word names are automatically formatted with `|` (`ignore Their|Name`) and routed to the server rather than whispered to your whisper tab peer.
- **Ordinary English whispers:** Typing normal sentences like `give me a minute` in a whisper tab still whispers as normal speech; hyphenated commands (`give-cookie`, `trade-add`, `gift-*`, `discard-*`, etc.) or `/give` / `` `give `` are routed as Furcadia speech-hook (`"`) commands.

---

## How do I report a bug safely?

Please open an issue on [GitHub Issues](https://github.com/morganlowe/native-furcadia/issues) and include:

1. Your **operating system** (distro/DE/Wayland or X11 on Linux, Windows version, or macOS version) and **client version**
2. Steps to reproduce the issue
3. Relevant terminal output or error messages

> **Never attach `config.ini` or raw credentials** to an issue — `config.ini` may contain saved account emails and passwords.

---

**Next:** [Developer & Architecture Guide](Developer-and-Architecture-Guide)
