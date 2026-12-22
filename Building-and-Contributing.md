# Building & Contributing

Contributions, bug fixes, and documentation improvements are welcome via Pull Requests against `main`.

---

## Tech Stack (Android)

From `gradle/libs.versions.toml`:

| Component | Version |
| :--- | :--- |
| **Kotlin** | `2.3.20` |
| **Android Gradle Plugin (AGP)** | `9.1.1` |
| **Compile / Target SDK** | `37` |
| **Min SDK** | `24` (Android 7.0+ build baseline; 8.0+ recommended) |
| **JVM Target** | `17` |
| **Jetpack Compose BOM** | `2026.09.00` |
| **Material 3** | `1.5.0-alpha22` |
| **Hilt / KSP** | `2.59.2` / `2.3.6` |
| **Room / DataStore** | `2.8.4` / `1.2.1` |
| **Navigation Compose** | `2.9.7` |
| **Coil** | `3.4.0` |
| **mpvlib** | `1.1.1` (from `mpvlibAndroid` releases) |
| **NanoHTTPD / OkHttp / Ktor** | `2.3.1` / `4.12.0` / `3.0.3` |
| **Lottie / Liquid Glass** | `6.4.0` / `2.0.1` |

---

## Gradle Module Map (`settings.gradle.kts`)

```text
KryptonPlayer
├── :app                     # Application entry point, nav graph, crash screen, icons
├── :core
│   ├── :agni
│   ├── :common              # Shared helpers, playback contracts, security manager
│   ├── :data                # Repositories, Discord RPC, Network Stream extractors
│   ├── :database            # Room database & migrations
│   ├── :datastore           # Preferences storage
│   ├── :domain              # Use cases & domain logic
│   ├── :media               # Media indexing utilities
│   ├── :model               # Shared data models
│   └── :ui                  # Shared Compose UI, NetworkStreamSheet, Mochi tokens, icons
└── :feature
    ├── :player              # Video player activity, libmpv / Media3 UI, gestures, X-Ray
    ├── :settings            # Settings hub, Appearance, General, Storage, Audio Lab, Discord
    └── :videopicker         # Home, Explore, Telegram Cloud UI & Guide, Highlights, Reels
```

*(Note: `:wear` exists in the repo but is currently commented out in `settings.gradle.kts`.)*

---

## Build Commands

### Android Release Build (matches CI)
```bash
chmod +x gradlew
./gradlew :app:assembleRelease -Dandroid.enableR8.fullMode=false -x test -x lint
```

### Security & Credential Leak Audit
Always run before committing or opening a PR:
```bash
python3 scripts/security_audit.py
```

---

## GitHub Actions Workflows (`.github/workflows/`)

| Workflow | Purpose |
| :--- | :--- |
| `android_build.yaml` | Builds Android APKs (`arm64-v8a`, `armeabi-v7a`, `universal`) |
| `windows_build.yaml` | Builds Windows x64 beta installers (`.exe`, `.msix`, `.zip`) |
| `linux_release.yaml` | Builds Linux Flatpak bundle |
| `snap_build.yaml` | Builds Ubuntu Snap package |
| `build_tdlib.yaml` / `build_tdlib_windows.yaml` | TDLib native build pipelines |
| `security_scan.yaml` | Scans tracked files for leaked secrets/tokens |
| `update-readme.yaml` | Auto-syncs README stats, latest release matrix & contributors |
| `pages.yml` | Deploys the GitHub Pages web store |

---

## PR Guidelines
1. Keep changes focused and avoid touching unrelated modules (`tdlib`, `mpv`, `PlayerActivity`, `Reels`) unless your fix requires it.
2. Never commit `local.properties`, keystores, bot tokens, or API secrets.
3. Run `python3 scripts/security_audit.py` and verify it passes with **0 leaks**.
4. Mention screenshots or before/after notes for UI changes.

## License & Open-Source Foundations
- Main repository: **GNU Affero General Public License v3.0 (AGPL-3.0)** — see [`LICENSE`](https://github.com/RoxyBasicNeedBot/Krypton-Player/blob/main/LICENSE).
- Linux desktop app (`linux/`): **GPL-3.0-or-later**.
- Built on great open-source projects including **Next Player**, **Mochy Music**, **MoonGetter**, **ResolveURL**, **BetterTwitFix**, **FixTweet**, **mpv-android**, **mpvRx**, **FFmpeg**, **libass**, **TDLib**, and **Cine** (Linux).
