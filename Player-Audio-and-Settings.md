# Player, Audio Lab & Settings

Krypton Player pairs a `libmpv` + Media3/FFmpeg playback core with a pure black AMOLED Compose UI, tactile motion, and deep customization.

<div align="center">
  <table>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_30.jpg" width="320" alt="X-Ray Cinema" /><br /><sub><b>X-Ray Cinema</b></sub></td>
      <td align="center"><img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_31.jpg" width="320" alt="Live Lyrics Overlay" /><br /><sub><b>Live Synced Lyrics</b></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_36.jpg" width="320" alt="Press and Hold Acceleration" /><br /><sub><b>Press &amp; Hold Acceleration</b></sub></td>
      <td align="center"><img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_33.jpg" width="320" alt="Subtitle Settings" /><br /><sub><b>Subtitle Settings</b></sub></td>
    </tr>
  </table>
</div>

---

## Playback & Controls
- **libmpv + FFmpeg + Anime4K:** Hardware-accelerated 10-bit HEVC, AV1, VP9, HDR10+, Dolby Vision, and custom GLSL shaders.
- **Gestures & HUDs:** Double-tap seek, vertical brightness and volume gesture HUDs, aspect ratio overrides, and configurable **Press & Hold Acceleration**.
- **Subtitles:** Track selector, styling, sync offset, online download, and local subtitle loading.
- **Audio Output:** Track switching, speaker badge, and **Live Buffer & Speed** indicator toggle.
- **Discovery & Metadata:** Home Hero Carousel, Explore movies/TV feed, Highlights feed & article reader, Best Of ranked picks, Posters & Backdrops gallery, and Cast & Crew profiles.

## X-Ray, Shazam & Creator Tools
- **Amazon X-Ray Cinema:** View scene cast, characters, and soundtrack context during playback.
- **Shazam Integration:** Identify songs playing inside a video with dynamic audio boost and soundtrack cards.
- **Live Synced Lyrics Studio:** Karaoke mode, focus line blur, adjustable text size, in-player lyrics overlay, and manual search fallback.
- **1-Tap Status & Reel Maker:** Export 5s / 10s / 15s / 30s vertical clips.
- **Ringtone & Audio Extractor:** Extract 15s / 30s / 45s / 60s HQ audio snippets.
- **Play on PC / USB Cinema:** Local LAN streaming to VLC or a desktop browser.
- **Krypton Hub Extras:** Watching Stats, Cinema Pass, Random Plays, Watch Party, and Backup/Restore.

---

## Audio Lab & Equalizer
Redesigned under `feature/settings/.../screens/audio/`:
- Dedicated `AudioLabController` and `AudioLabChrome` UI for fine-tuning audio output and equalizer preferences inside a clean dark card layout.

## Settings Sections
Organized with collapsing blur headers, grouped monochrome `#1C1C1E` cards, and `32.dp` circular icons:
- **Appearance:** Live search, landscape 2-column layout with cutout insets, font card (`useSystemFont`), **Blur** live preview (Soft / Balanced / Heavy + `8–64px` slider), swipeable **Navigation Bar** & **Slider Styles** (Standard / Wavy / Thick / Simple), **Pure Black** OLED toggle, Palette Picker & Theme Creator.
- **General:** Live search, safe-guarded system links for **App language** (API 33+ fallback) and **App permissions & info**, live thumbnail cache size, and danger-tinted **Reset settings**.
- **Storage:** Animated segmented **Overall** & **Breakdown** usage bars, low-space hints, step sliders for **Maximum cache size** and **Keep unused media**, **Manage cache items** bottom sheet, plus **Save to gallery** and **Automatic downloads** switches.
- **Decoder, Player, Gestures, Subtitle, Lyrics, Media Library, Thumbnail, Stats & Discord RPC:** Dedicated focused screens under `feature/settings/.../screens/`.
