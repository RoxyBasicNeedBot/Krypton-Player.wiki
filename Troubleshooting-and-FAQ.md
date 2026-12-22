# Troubleshooting & FAQ

## Telegram Cloud

**Q: The app says my linking code is invalid or expired.**
- Open **[@kryptonplayerbot](https://t.me/kryptonplayerbot)**, send `/token`, and paste the newest code. You can paste either the plain code or the full message/link — Krypton Player strips `/start `, `/token `, `start=`, and `token=` automatically.

**Q: Playback shows HTTP 403 / authorization expired.**
- Your Telegram streaming token has likely expired. Send `/token` to `@kryptonplayerbot` and reconnect your account.

**Q: Do I have to enter my phone number or OTP?**
- No. Telegram Cloud links using only the bot-issued token code.

---

## Network Stream

**Q: A hoster link fails with HTTP 403 or stops loading.**
- Open the **Settings** tab (4th icon) in Network Stream, expand **Advanced: Website headers**, and enter the matching `Referer` URL (or leave blank for normal links).
- Retry the link — the resolver also retries with header fallbacks and refreshes expiring signed URLs automatically.

**Q: Downloads pause or stop when I leave the app.**
- Make sure **Download notifications** is turned **On** in **Network Stream → Settings**. Android 8+ may kill background tasks if no foreground notification is active.

**Q: A stream stutters or shows green lines.**
- Toggle **Hardware video decoding** **Off** inside **Network Stream → Settings** and replay the link.

**Q: Where are completed Network Stream downloads saved?**
- Downloads stage safely in private cache as `.part` files and move into `Downloads/KryptonPlayer` once completed.

---

## Playback & Storage

**Q: How do I clear cached thumbnails or temporary media?**
- Go to **Settings → Storage**. Use the segmented usage bars to inspect space, adjust **Maximum cache size** and **Keep unused media**, or open **Manage cache items**. Files stored inside Telegram Cloud remain untouched.

**Q: Why is a new desktop feature missing on Windows/Linux?**
- Windows x64 and Linux builds are in **Beta**. Android (`arm64-v8a` APK) always receives the latest stable features first.

---

## Reporting a Bug
1. Use the in-app **Dump Log & Create Issue** option (when available) so diagnostics attach automatically.
2. Or open an issue on **[GitHub Issues](https://github.com/RoxyBasicNeedBot/Krypton-Player/issues)** with:
   - Device / OS version & Krypton Player version
   - Steps to reproduce
   - Screenshot or error code/diagnostics block (remove any personal tokens first!)
3. For quick community help, join **[@KryptonPlayer](https://t.me/KryptonPlayer)**.
