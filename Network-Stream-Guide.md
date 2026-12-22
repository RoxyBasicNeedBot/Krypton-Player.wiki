# Network Stream Guide

Krypton Player ships a **pure Kotlin Network Stream Hub** with dedicated per-site extractors, built-in security verification, and a background-capable downloader — with no external Cobalt dependency.

<div align="center">
  <img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_02.jpg" width="220" alt="Network Stream Hub" />
</div>

---

## Navigation & Layout

The Network Stream screen uses a focused monochrome UI with **Back** and your **Profile Avatar** in the top bar and a **4-tab bottom dock**:

1. **Stream** — Paste any video link, direct HLS/DASH/MP4 URL, or hoster page link to resolve and play or download.
2. **Protocols** — Browse supported hosts, protocols, and quick format info.
3. **Library** — Styled after the Telegram Downloads view with:
   - Live transfer speed / paused status header and bulk **Pause All / Resume All** & **Cancel All** buttons.
   - 3-tab Mochi pill bar: **Downloads** | **All** | **Favorites**.
   - Large `178.dp` cards for active/paused/failed/cancelled downloads with progress wash, status & size chips, Pause/Resume/Retry/Cancel/Delete buttons, shadowed title, monospace `[%] done / total • speed • ETA` telemetry, and bottom progress bar.
   - Compact thumbnail rows for completed downloads and recent/favorite stream history.
4. **Settings** — Plain-English controls for everyday users:
   - **Download notifications** — Live progress, speed, Pause & Resume controls in the notification shade (keeps downloads running when you leave the app).
   - **Auto-open hoster links** — Automatically resolves playable video streams from supported hosters instead of opening a web page.
   - **Hardware video decoding** — Uses your device's video chip for smoother HLS/MKV playback and lower battery use.
   - **Advanced: Website headers** *(collapsible)* — Optional `Referer` and `User-Agent` overrides when a site blocks direct requests (HTTP 403).

---

## Supported Providers (40 Extractors + Direct Protocols)

| Category | Providers |
| :--- | :--- |
| **Direct & Embed Hosters (21)** | LuluStream &bull; Streamtape &bull; DoodStream &bull; StreamWish &bull; VidHide / FileLions &bull; FileMoon &bull; Vidara &bull; MixDrop &bull; VOE &bull; Vidoza &bull; Mp4Upload &bull; Vidmoly &bull; Uqload &bull; Sendvid &bull; YourUpload &bull; Fireload &bull; Hexload &bull; 1CloudFile &bull; RPMStream &bull; Savefiles &bull; Vimeos |
| **Cloud & Video Archives (9)** | Google Drive &bull; Dropbox &bull; Archive.org &bull; Pixeldrain &bull; GoFile &bull; MediaFire &bull; OK.ru &bull; VK Video &bull; Mail.ru |
| **Social / Creator Direct Extractors (10)** | Instagram &bull; TikTok &bull; X / Twitter &bull; Facebook &bull; Reddit &bull; Dailymotion &bull; Vimeo &bull; Bilibili &bull; Twitch &bull; Streamable |
| **Direct Protocols** | HLS (`.m3u8`) &bull; DASH (`.mpd`) &bull; MP4 / MKV / WebM &bull; RTSP / RTMP / UDP / TDLib |

*(39 providers ship official brand icons in-app and in the README; RPMStream appears as a text entry.)*

---

## Architecture (For Contributors)

Located under `core/data/src/main/java/dev/roxy/kryptonplayer/core/data/network/extractor/`:

| File | Responsibility |
| :--- | :--- |
| `NetworkStreamHostResolver.kt` | Routes URLs to the matching pure-Kotlin extractor |
| `HostStreamParsers.kt` | Direct & embed hoster parsers |
| `MoonGetterParsers.kt` | Additional hoster parsers (including FileMoon-family flows) |
| `SocialStreamParsers.kt` | Social & creator direct video extractors |
| `JsUnpacker.kt` | Pure Kotlin JavaScript packer/deobfuscator helper |
| `StreamSecurityGuard.kt` | Blocks unsafe URLs, private-network leaks, APKs/EXEs, ads & trackers |
| `StreamMediaVerifier.kt` | Verifies playable media responses (magic header / M3U8 playlist checks) |
| `NetworkStreamDownloader.kt` | Range-resume HTTP/HLS downloader with retries, `.part` staging & deduplication |
| `NetworkStreamDownloadService.kt` | Foreground `dataSync` service for background downloads & notification actions |
| `NetworkStreamModels.kt` | Shared DTOs, status enums, and host metadata |

---

## Reliability & Background Downloads

- Downloads stage to a `.part` file in private cache and move to `Downloads/KryptonPlayer` only once complete, keeping Pause/Resume safe across restarts.
- Automatic HTTP Range resume, `Accept-Encoding: identity`, extended read timeouts, header fallbacks on 401/403, and fresh link re-resolution help recover flaky hosts.
- When **Download notifications** is turned **Off**, the notification is removed and no alerts are posted (note: Android 8+ may pause background downloads if the OS kills the app without a foreground notification).
