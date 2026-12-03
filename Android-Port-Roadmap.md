# Android Port Roadmap

> **Status: Future / Experimental Option**  
> An Android port has had early exploratory groundwork started locally, **is not actively worked on right now**, and **is not shipped in public releases**. Desktop Linux, Windows, and macOS remain the primary focus.

---

## Vision & Planned Architecture

Because the core client (`furcadia_client`) is already written in pure Rust with cleanly separated networking, protocol, authentication, map, and archive decoders, an Android build is a natural future option rather than a rewrite from scratch.

The planned design keeps the desktop client untouched while wrapping the core library in a self-contained Android crate (`furcadia_android`):

- **Shared Rust Core:** Reuses `assets`, `auth`, `chat`, `client`, `config`, `fox`, `map`, `pounce`, `protocol`, `rch`, `world`, and related core modules.
- **No External Subprocesses:** Uses in-process HTTP rather than spawning `curl`, plus Android-aware storage paths.
- **Mobile UI Shell:** A touch-friendly mobile interface tailored for phone viewports, with `windowSoftInputMode="adjustResize"` so the on-screen keyboard resizes the viewport cleanly instead of hiding the chat bar.
- **Android Platform Target:** Gradle application (`org.furcadia.nativeclient`) targeting `minSdk 26` / `targetSdk 35` for `arm64-v8a` (phones) and `x86_64` (emulators).
- **TLS Compatibility:** Keeps the desktop game-socket behavior (vendored OpenSSL TLS 1.2 with `@SECLEVEL=0` for Furcadia's 1024-bit DHE game server).

---

## Early Groundwork vs. Future Work

### What Has Been Explored So Far

- Core library compilation and a desktop preview shell for the mobile layout
- Initial Gradle / NDK (`cargo-ndk`) build scaffolding for `arm64-v8a` and `x86_64` debug/release APKs

### What Still Needs Work Before Any Public Release

- **Real Device & Emulator Testing:** End-to-end validation on physical Android devices and emulators
- **Touch & Mobile UX Polish:** Ergonomics for dream navigation, multi-alt tabs, whisper tabs, and Trade/Gift/Cookie menus on small screens
- **Android Platform Integration:** Kotlin/Java helpers for background/push-style notifications, Storage Access Framework (SAF) file picking for asset/sync folders, and permission flows
- **Release Signing & Distribution:** Proper release keystore signing and distribution packaging (replacing debug-key sideloading)

---

## Following Progress

Public desktop releases are tracked on the [Releases page](https://github.com/morganlowe/native-furcadia/releases). If you are interested in helping test or shape the Android port down the road, feel free to share feedback on [GitHub Issues](https://github.com/morganlowe/native-furcadia/issues).
