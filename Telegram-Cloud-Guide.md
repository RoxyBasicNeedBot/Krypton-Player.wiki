# Telegram Cloud Guide

<div align="center">
  <img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_03.jpg" width="210" alt="Telegram Cloud" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_04.jpg" width="210" alt="Telegram Channels" />&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/RoxyBasicNeedBot/Krypton-Player/main/assets/screenshots/showcase/shot_05.jpg" width="210" alt="Telegram Library" />
</div>

## What Is Telegram Cloud?

**Telegram Cloud** turns Telegram into your personal cloud video library inside Krypton Player. Save or forward videos to **[@kryptonplayerbot](https://t.me/kryptonplayerbot)**, then stream them directly in HD without filling up your phone storage — or download them locally for offline watching.

*(Inside the app, tap the **Info** icon or **How Telegram Cloud works** on the connect screen to open the interactive collapsible guide sheet.)*

---

## Core Features

| Feature | What It Does |
| :--- | :--- |
| **Direct HD Streaming** | Plays videos and clips straight from Telegram via TDLib / streaming proxy without waiting for a full download. |
| **Offline Downloads & Auto-Cache** | Save videos locally with Pause, Resume, and Retry controls, plus separate Wi-Fi and mobile data auto-download toggles. |
| **Channels, Search & Resume** | Add Telegram channels to browse videos and posts, search across your library, filter downloaded-only, like favorites, and continue where you left off. |
| **Watch Party & Share Links** | Host synced watch rooms via room code or QR scan so friends stay in sync, or generate time-limited share links for any video. |
| **Multi-Account & Vertical Reels** | Link and switch between multiple Telegram Cloud accounts from the Account Switcher, and swipe through clips in full-screen Reels mode. |

---

## How It Works (Step-by-Step)

1. **Open the bot in Telegram:** Visit **[t.me/kryptonplayerbot](https://t.me/kryptonplayerbot)** and tap **Start**.
2. **Add your videos:** Send or forward any video/movie file directly to the bot (after linking, you can also add Telegram channels inside the app).
3. **Request your linking code:** Send `/token` to the bot to generate your unique code (for example `ARCH-XXXX` or a bot deep link).
4. **Paste the code in Krypton Player:** Open the **Telegram Cloud** icon from the top bar, paste the code (the app strips `/start `, `/token `, `start=`, or `token=` prefixes automatically), and tap **Link Account**.
5. **Stream, download & organize:** Your Telegram Cloud library syncs right away so you can stream, download, search, or start a Watch Party.

---

## Bot Commands

| Command / Link | Purpose |
| :--- | :--- |
| `/start` | Starts the bot and displays the welcome menu. |
| `/token` | Generates or refreshes your app linking code. |
| `/learn` | Opens the quick usage guide directly inside Telegram. |
| `https://t.me/kryptonplayerbot` | Official bot link. |

---

## Privacy & Safety

- **Token-only linking:** The connect screen never asks for your Telegram phone number, password, or OTP login code.
- **Rotate or unlink anytime:** Send `/token` to refresh access, or disconnect/remove any account from the **Account Switcher**.
- **Storage stays clean:** Streaming does not permanently save full videos to device storage; files are only stored locally when you download them.
- **Cache limits:** Manage maximum cache size and media retention inside **Settings → Storage**.

---

## Troubleshooting

- **Code says invalid or expired:** Send `/token` again in `@kryptonplayerbot` and paste the newest code.
- **HTTP 403 / authorization expired while streaming:** Request a fresh `/token` from the bot and reconnect your account.
- **Using more than one account:** After linking once, open the **Account Switcher** inside Telegram Cloud to add or switch between accounts.
