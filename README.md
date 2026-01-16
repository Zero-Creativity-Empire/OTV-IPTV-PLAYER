# ØTV Releases (Public)

This repository hosts **public release builds** for **ØTV Player**, a cross-platform **IPTV player application**.

ØTV is a **player only**. It **does not provide, host, sell, or bundle any TV channels, movies, streams, or IPTV subscriptions**. You must use your own legal playlist/provider credentials.

---

## Downloads

Go to the **Releases** page and download the installer for your platform:

- **Windows**: `.exe` (NSIS) or `.msi`
- **macOS**: `.dmg`
- **Linux**: `.AppImage`, `.deb`, `.rpm`

Each release includes checksums where available.

---

## Demo Playlist (for testing)

For app review/testing and quick evaluation, you can use our public demo M3U playlist:

- Demo M3U: `https://otvapp.com/demo/otv-demo.m3u`

**How to use it**
1. Open ØTV
2. Add Provider / Add Playlist
3. Choose **M3U / M3U8**
4. Paste the demo URL
5. Save / Import

The demo catalog is automatically organized into **Live TV**, **Movies**, and **Series**.

---

## Supported Provider Types

ØTV supports connecting to common IPTV sources, such as:
- **M3U / M3U8 playlists**
- **Xtream Codes** (XC API)
- **Stalker portals** (where supported)

Availability can vary by platform/build.

---

## Security and Integrity

### macOS (Gatekeeper / Notarization)
Official macOS builds are signed and notarized. If macOS warns that the app is from an unidentified developer, confirm that you downloaded it from this repository’s Releases page.

### Windows (SmartScreen)
Windows may show SmartScreen prompts on newer or less-downloaded builds. Download only from this repository’s Releases page.

### Linux
AppImage builds are portable; `.deb`/`.rpm` integrate with package managers.

---

## Privacy

ØTV is designed to minimize data collection. Depending on your configuration, the app may store local preferences (e.g., player settings) on your device. For details, see:
- Privacy Policy: `https://otvapp.com/privacy`

---

## Legal

- ØTV is a **media player** and **does not include or distribute any copyrighted content**.
- You are responsible for ensuring that you have the legal right to access and play any streams you add.

---

## Support

- Website: `https://otvapp.com`
- Support: `https://otvapp.com/support` (or your preferred support URL)

When reporting issues, include:
- Your platform (Windows/macOS/Linux) and version (e.g., `v0.5.3`)
- Provider type (M3U/Xtream/Stalker)
- Repro steps and logs if possible

---

## Notes for Contributors

This repository is for **release distribution only**.  
If you are looking for the source code or want to contribute, please refer to the main ØTV development repository (if/when published).
