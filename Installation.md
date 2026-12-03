# Installation

Prebuilt packages for Linux, Windows, and macOS are published on the [GitHub Releases page](https://github.com/morganlowe/native-furcadia/releases). You can also build a local Flatpak or compile directly from source.

---

## Prebuilt Packages

| Platform | Release Asset |
| --- | --- |
| Arch Linux, CachyOS, Manjaro, EndeavourOS | `furcadia-native-<version>-1-x86_64.pkg.tar.zst` |
| Debian, Ubuntu, Linux Mint | `furcadia-native_<version>_amd64.deb` |
| Fedora, RHEL, Rocky, AlmaLinux, openSUSE | `furcadia-native-<version>-1.<dist>.x86_64.rpm` |
| Windows 64-bit | `FurcadiaNative-Setup-<version>-x86_64.exe` |
| macOS (Apple Silicon) | `FurcadiaNative-<version>-macos-arm64.dmg` |

### Arch Linux / CachyOS / Manjaro / EndeavourOS

```sh
sudo pacman -U ./furcadia-native-<version>-1-x86_64.pkg.tar.zst
```

### Debian / Ubuntu / Linux Mint

```sh
sudo apt install ./furcadia-native_<version>_amd64.deb
```

### Fedora / RHEL / Rocky / AlmaLinux / openSUSE

```sh
# Fedora / RHEL / Rocky / AlmaLinux
sudo dnf install ./furcadia-native-<version>-1*.x86_64.rpm

# openSUSE
sudo zypper install --allow-unsigned-rpm ./furcadia-native-<version>-1*.x86_64.rpm
```

### Windows (64-bit)

Run `FurcadiaNative-Setup-<version>-x86_64.exe`. The installer sets up both `furc-gui` and `furc-cli`, creates a Start Menu shortcut, and registers an uninstaller in Windows Apps & Features.

### macOS (Apple Silicon)

Open `FurcadiaNative-<version>-macos-arm64.dmg` and drag **Furcadia Native Client** into **Applications** (`furc-cli` is also bundled inside `Contents/MacOS/`).

Because the macOS build is ad-hoc signed without an Apple Developer notarization certificate, clear the quarantine attribute before launching if Gatekeeper blocks it:

```sh
xattr -dr com.apple.quarantine "/Applications/Furcadia Native Client.app"
```

> **macOS Testers Welcome:** macOS builds are generated via CI, and additional hands-on testing from macOS users is actively appreciated. Please report any platform quirks on [GitHub Issues](https://github.com/morganlowe/native-furcadia/issues).

---

## Flatpak (Linux)

A Wayland-ready Flatpak manifest (`io.github.morganlowe.FurcadiaNative`) targeting the Freedesktop `26.08` runtime is included in `packaging/flatpak/`. Its Rust crates are pinned in `packaging/flatpak/cargo-sources.json` for offline, reproducible builds.

### Install Locally with `flatpak-builder`

```sh
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
flatpak install --user flathub \
  org.freedesktop.Platform//26.08 \
  org.freedesktop.Sdk//26.08 \
  org.freedesktop.Sdk.Extension.rust-stable//26.08

flatpak-builder --user --install --force-clean --install-deps-from=flathub \
  build-dir packaging/flatpak/io.github.morganlowe.FurcadiaNative.yml
```

### Build a Standalone `.flatpak` Bundle

```sh
flatpak-builder --force-clean --repo=repo build-dir packaging/flatpak/io.github.morganlowe.FurcadiaNative.yml
flatpak build-bundle repo FurcadiaNative.flatpak io.github.morganlowe.FurcadiaNative
```

### Flatpak Sandbox & Permissions

The Flatpak manifest grants only what the client needs — without broad access to your home directory:

- Wayland with XWayland fallback (`--socket=wayland`, `--socket=fallback-x11`)
- OpenGL (`--device=dri`), IPC (`--share=ipc`), network (`--share=network`), and PulseAudio (`--socket=pulseaudio`)
- Portal URI handling (`org.freedesktop.portal.*`)
- KDE StatusNotifier tray (`org.kde.StatusNotifierWatcher`)
- Per-application XDG config and data directories remain isolated inside the Flatpak sandbox.

> **Note for Flathub Submissions:** `packaging/flatpak/io.github.morganlowe.FurcadiaNative.yml` currently uses a local directory source for building from a checkout. Any future Flathub submission must switch to a pinned upstream tag and commit.

---

## Building from Source

You need the [stable Rust toolchain](https://www.rust-lang.org/tools/install). On Linux, install the system development libraries required by `eframe`/`winit` and OpenSSL (`libx11`, `libxcb`, `libxkbcommon`, OpenGL, and `openssl`/`pkg-config` dev packages).

```sh
git clone https://github.com/morganlowe/native-furcadia.git
cd native-furcadia
cargo build --release --locked --bins
```

The compiled binaries are written to:

- `target/release/furc-gui` (graphical client)
- `target/release/furc-cli` (command-line client)

Launch the desktop client with:

```sh
./target/release/furc-gui
```

### Building Native Installer Packages from Source

- **Arch Linux (`makepkg`):**
  ```sh
  sudo pacman -S --needed base-devel rust git libx11 libxcb libxkbcommon libglvnd curl bzip2 unzip openssl pkgconf
  cd packaging/arch && makepkg -si
  ```
- **Debian / Ubuntu / Linux Mint (`.deb`):**
  ```sh
  sudo apt-get install -y build-essential dpkg-dev pkg-config libssl-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev curl bzip2 unzip
  ./packaging/debian/build-deb.sh
  ```
- **Fedora / RHEL / openSUSE (`.rpm`):**
  ```sh
  sudo dnf install -y rpm-build gcc gcc-c++ make perl-core pkgconf-pkg-config libxcb-devel libxkbcommon-devel libX11-devel mesa-libGL-devel curl bzip2 unzip
  ./packaging/rpm/build-rpm.sh
  ```
- **Windows (Inno Setup `.exe`)** *(requires MSVC C++ Build Tools + Inno Setup 6)*:
  ```powershell
  cargo build --release --locked --bins
  & "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" packaging\windows\installer.iss
  ```
- **macOS (`.dmg`)** *(requires Xcode Command Line Tools)*:
  ```sh
  ./packaging/macos/build-dmg.sh
  ```

---

**Next:** [Getting Started](Getting-Started)
