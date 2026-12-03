<div align="center">
  <img src="https://raw.githubusercontent.com/morganlowe/native-furcadia/main/native-icon.png" alt="Furcadia Native Client icon" width="84" />
  <h1>Furcadia Native Client Wiki</h1>
  <p><strong>A fast, standalone native desktop client for exploring Furcadia dreams, trading, roleplaying, and keeping up with the people you know — on Linux, Windows, and macOS, with no Wine required.</strong></p>
  <p>
    <img src="https://img.shields.io/github/v/release/morganlowe/native-furcadia?label=Version&style=flat-square" alt="Latest release" />
    <img src="https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-blue?style=flat-square" alt="CC BY-NC-SA 4.0 license" />
    <img src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS-lightgrey?style=flat-square" alt="Linux, Windows, and macOS" />
    <img src="https://img.shields.io/badge/Stack-Rust%20%7C%20egui-orange?style=flat-square&logo=rust&logoColor=white" alt="Built with Rust and egui" />
  </p>
</div>

---

![Furcadia Native Client with fictional demo characters, Furcadia-formatted emotes and chat, whisper tabs, Pounce, and Saved Dreams](https://raw.githubusercontent.com/morganlowe/native-furcadia/main/mockups/demo-chat-screenshot-reference-v3.png)

**Furcadia Native Client** is an independent, natively compiled Rust client built with `egui`. It runs standalone out of the box on clean Linux, Windows, and macOS installs — automatically fetching stock modern and legacy game patches, species, dynamic Digo avatars, portraits, and dreams without requiring Wine or a pre-existing Furcadia installation — while still letting you import your existing Windows or Wine Furcadia files whenever you want.

---

## Quick Navigation

| Page | What You'll Find |
| --- | --- |
| [Installation](Installation) | Prebuilt packages for Linux, Windows, and macOS, Flatpak builds, and compiling from source |
| [Getting Started](Getting-Started) | First-run default asset downloader, logging in, Character Select, and multi-alt tabs |
| [User Guide](User-Guide) | Dream rendering, chat & whisper tabs, Player Card (Cookies, Gifts, Secure Trade), Pounce & tray |
| [Keyboard Shortcuts & Commands](Keyboard-Shortcuts-and-Commands) | Complete reference of GUI hotkeys (`F1`–`F11`, `Ctrl` bindings) and chat/wire commands |
| [Settings & Customization](Settings-and-Customization) | Dream Window themes, fonts, RGB color profiles, alerts, cache tools, and file paths |
| [Importing & Cloud Sync](Importing-and-Cloud-Sync) | Windows/Wine importer, shared vs. per-character logging, and Nextcloud/Drive/Dropbox sync |
| [Command-Line Client](Command-Line-Client) | Terminal client (`furc-cli`) flags, examples, and interactive slash commands |
| [Troubleshooting & FAQ](Troubleshooting-and-FAQ) | Legacy TLS notice, portrait/cache refreshes, macOS Gatekeeper, Linux tray, and bug reporting |
| [Developer & Architecture Guide](Developer-and-Architecture-Guide) | Crate modules, archive/map formats, security bounds, testing, and packaging |
| [Android Port Roadmap](Android-Port-Roadmap) | Early experimental status and future direction for an Android port |

---

## Three Ways to Use It

- **GUI (`furc-gui`)** — Full desktop client with dream rendering, multi-alt character tabs, whisper tabs, Trade/Gift/Cookie player card menus, Pounce, log viewer, importer, and cache management.
- **CLI (`furc-cli`)** — Terminal client for connecting, chatting, sending raw protocol commands, and watching Pounce friends from a shell or script.
- **Rust Library (`furcadia_client`)** — Reusable crate covering Furcadia networking, protocol parsing/encoding, authentication, map and FOX5/FSH archive decoding, palette remapping, and world state.

## Latest Release Highlights (`v3.0.x`)

- **v3.0.3** — Fixes `ignore <furre>` directly from the chat box (including multi-word `Their|Name` normalization and whisper-tab routing) while preserving `ignore off` and `list ignores`.
- **v3.0.2** — Byte-exact account color code decoding and mojibake repair on Character Select (fixing Humans `0x83` and other high-byte species), raw color byte login, and improved dynamic Digo avatar archive fallback.
- **v3.0.1** — Shows each character's real species, gender, colors, saved description, costume/Digo species, and custom portrait on Character Select before first login; left-click chat names to look, right-click for player menu.
- **v3.0.0** — Automatic Default Furcadia Assets downloader (first-run setup + Settings → Cached Downloads), Wayland-ready Flatpak packaging, per-character mention nicknames, `↻ Refresh` portrait/cache button on Character Select, and 125 passing tests.

---

- [Download Latest Release](https://github.com/morganlowe/native-furcadia/releases)
- [Report a Bug or Request a Feature](https://github.com/morganlowe/native-furcadia/issues)
