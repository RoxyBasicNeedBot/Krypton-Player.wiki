# Windows & Linux Desktop Apps (Beta)

Desktop builds are under active **Beta** development. For the most stable daily experience right now, use the **[Android `arm64-v8a` APK](Installation-and-Downloads)**.

---

## Windows x64 (Beta)
- **Directories:** `windows-rs/` and `windows-installer/`
- **Playback engine:** `libmpv-2.dll` with Anime4K + `hdr-toys` shader support
- **CI workflow:** `.github/workflows/windows_build.yaml`
- **Artifacts:**
  - `KryptonPlayer-Setup-x64.exe` (Setup installer)
  - `KryptonPlayer-x64.msix` (MSIX package)
  - `KryptonPlayer-win-x64-portable.zip` (Portable ZIP)

---

## Linux amd64 (Beta)
- **Directory:** `linux/`
- **UI stack:** Native **GTK4 + Libadwaita** shell (collapsible sidebar, Home recent cards, Video & Music library, Play Queue, floating Mini-Player)
- **Playback engine:** Hardware-accelerated **`libmpv`** OpenGL viewport with auto-hiding OSD controls
- **Audio & Subtitles:** Full track selection, sync offsets, speed presets, A-B loop, video equalizer/flip controls
- **Desktop integration:** MPRIS2 media keys, file-manager associations, and XDG Portal support for Flatpak
- **CI workflows:** `.github/workflows/linux_release.yaml` and `.github/workflows/snap_build.yaml`

<div align="center">
  <img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/linux/screenshots/window.png" width="540" alt="Krypton Player Linux" />
</div>

### Build Linux from Source
```bash
cd linux
meson setup _build --prefix="$HOME/.local"
meson compile -C _build
meson install -C _build
```

### Validate Flatpak / Flathub Manifest
- Local / GNOME Builder manifest: `linux/build-aux/flatpak/io.github.roxybasicneedbot.Krypton-Player.json`
- Flathub submission manifest: `linux/build-aux/flatpak/flathub/io.github.roxybasicneedbot.Krypton-Player.json`

```bash
flatpak run --command=flatpak-builder-lint org.flatpak.Builder manifest build-aux/flatpak/flathub/io.github.roxybasicneedbot.Krypton-Player.json
```

### Install Flatpak Bundle
```bash
flatpak install --user KryptonPlayer-linux-x86_64.flatpak
```

*(Linux source in `linux/` is licensed under **GPL-3.0-or-later**.)*
