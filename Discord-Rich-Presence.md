# Discord Rich Presence

Show what you're watching live on your Discord profile using **Gateway v9/v10 WebSocket** with burst-safe updates, reconnect backoff, and automatic cleanup.

---

## Features
- **Live Watching Status Preview Card:** Preview your Discord avatar, banner, bio, and ticking playback timer inside **Settings → Discord RPC**.
- **OAuth2 PKCE + Direct Token Sign-In:** Zero embedded app secrets — connect via browser PKCE or a verified session token.
- **Dynamic Artwork Mapping:** Maps active stream posters and cached Telegram video thumbnails to your live presence automatically.
- **Activity Types:** Switch between **Watching**, **Playing**, or **Listening**.
- **Custom Templates:** Format status lines using dynamic placeholders:

| Placeholder | Replaced With |
| :--- | :--- |
| `{title}` | Current video or stream title |
| `{quality}` | Stream / file quality label |
| `{resolution}` | Video resolution (e.g. `1080p`, `4K`) |
| `{codec}` | Video codec (e.g. `HEVC`, `AV1`, `H.264`) |
| `{hdr}` | Dynamic range tag (e.g. `HDR10+`, `DV`) |
| `{source}` | Playback source (`Local`, `Telegram Cloud`, `Stream`) |

---

## Setup Steps
1. Open **Settings → Discord RPC**.
2. Sign in using **OAuth2 PKCE** (recommended) or paste a direct verified session token.
3. Choose your preferred activity mode (**Watching** / **Playing** / **Listening**) and customize your display template.
4. Play any local, Telegram Cloud, or Network Stream video to see your live status update automatically.

> **Security Note:** Krypton Player never ships hardcoded Discord client secrets or private tokens in the repository; every push is verified by `python3 scripts/security_audit.py` on CI.
