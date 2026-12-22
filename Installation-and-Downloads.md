# Installation & Downloads

Download verified builds exclusively from **[GitHub Releases](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest)** or the **[Web Store](https://roxybasicneedbot.github.io/Krypton-Player/)**.

> **Recommended:** Use the **Android `arm64-v8a` APK** for the most stable daily experience. Windows and Linux builds are currently **Beta**.

---

## Android (Stable &bull; Android 8.0+ / minSdk 24)

| Package | Architecture | Best For | Direct Link |
| :--- | :--- | :--- | :--- |
| **`app-arm64-v8a-release.apk`** | 64-bit ARM (`arm64-v8a`) | Almost all modern Android phones & tablets *(Recommended)* | [Download](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest/download/app-arm64-v8a-release.apk) |
| **`app-armeabi-v7a-release.apk`** | 32-bit ARM (`armeabi-v7a`) | Older Android devices | [Download](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest/download/app-armeabi-v7a-release.apk) |
| **`app-universal-release.apk`** | Combined ABIs | If you are unsure of your device architecture | [Download](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest/download/app-universal-release.apk) |

### Install Steps (Android)
1. Download the APK above (usually `app-arm64-v8a-release.apk`).
2. Tap the downloaded APK in your browser or file manager.
3. If prompted, allow **Install unknown apps** for that app.
4. Launch **Krypton Player** and grant media/storage access so local videos can be indexed.

---

## Windows x64 (Beta)

| Package | Description | Direct Link |
| :--- | :--- | :--- |
| **`KryptonPlayer-Setup-x64.exe`** | Standard Windows installer (recommended for Beta testing) | [Download](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest/download/KryptonPlayer-Setup-x64.exe) |
| **`KryptonPlayer-x64.msix`** | Packaged MSIX installer | [Download](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest/download/KryptonPlayer-x64.msix) |
| **`KryptonPlayer-win-x64-portable.zip`** | Extract-and-run portable build | [Download](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest/download/KryptonPlayer-win-x64-portable.zip) |

---

## Linux amd64 (Beta)

| Package | Format | Notes |
| :--- | :--- | :--- |
| **`KryptonPlayer-linux-x86_64.flatpak`** | Flatpak bundle | [Download from latest release](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest/download/KryptonPlayer-linux-x86_64.flatpak) |
| **`krypton-player_*_amd64.snap`** | Ubuntu Snap | See latest release / README badge for the published Snap artifact |

See **[Windows & Linux (Beta)](Desktop-Apps-Windows-and-Linux)** for install commands and building from source.

---

## Verifying Checksums

Releases include SHA-256 files (`KryptonPlayer-windows.sha256`, `KryptonPlayer-linux.sha256`, `krypton-player_*.snap.sha256`) on the [Latest Release](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest) page.

```bash
# Linux / macOS
sha256sum -c KryptonPlayer-linux.sha256
```

```powershell
# Windows PowerShell
Get-FileHash .\KryptonPlayer-Setup-x64.exe -Algorithm SHA256
```

> **Latest published stable/beta release tag:** check [GitHub Releases](https://github.com/RoxyBasicNeedBot/Krypton-Player/releases/latest) (currently `v0.16.119`). Draft builds may appear in the Releases tab for CI testing.
