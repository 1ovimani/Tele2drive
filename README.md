# Tele2Drive

**A Telegram-powered cloud storage and file manager for Android.**

Tele2Drive helps you manage files stored in a private Telegram channel, upload and download files, share links, stream media, and transfer files over Wi-Fi using FTP.

> **Project status:** Community release documentation for Tele2Drive v1.3. The Android APK is distributed separately when attached to a GitHub Release.

## Features

### Cloud storage
- Uses a private Telegram channel as the file-storage backend.
- Organize files with folders, search, categories, sorting, and list/grid views.
- Browse Photos, Videos, Documents, and Audio.

### Upload and download
- Upload files from your device or through Android's Share menu.
- Track transfer progress; cancel or retry transfers.
- Create Telegram share links and revoke links when supported by the app.

### Media player
- Stream supported video and audio without first downloading the entire file.
- Playback gestures, speed controls, subtitle/audio-track selection, screen lock, picture-in-picture, and resume playback.

### FTP transfer
- Transfer files between your phone and a computer over the same Wi-Fi network.
- Compatible FTP clients include FileZilla and other standard FTP clients.

### Design and privacy
- Modern Android interface with vector icons.
- Telegram API credentials are intended to be stored encrypted on the device.
- Login session can be retained on the device.

## Download

See the repository's **Releases** page for installable APK builds:

[GitHub Releases](https://github.com/1ovimani/Tele2drive/releases)

The currently supplied build is named **Tele2Drive-v1.3-32bit.apk** and is intended for compatible 32-bit ARM Android devices. Check each release's notes and device compatibility before installing.

## Installation

1. Download the APK from the Releases page.
2. Open the downloaded APK on your Android device.
3. If Android asks, allow installation from the browser or file manager you used.
4. Install and open Tele2Drive.
5. Follow the in-app Telegram/API setup instructions.

See the [Bangla installation guide](docs/INSTALLATION_BN.md) or [English installation guide](docs/INSTALLATION_EN.md).

## Important notes

- “Unlimited cloud storage” describes the app's storage model; actual availability, upload size, download speed, and access remain subject to Telegram's current limits, account status, policies, and network conditions.
- The stated per-file sizes (2 GB, or up to 4 GB with Telegram Premium) may change with Telegram's policies and account eligibility. Verify current limits before relying on them.
- Share links may expose the linked file to anyone who obtains the link. Revoke links when they are no longer needed.
- FTP should only be enabled on trusted networks. Use a strong password if the app provides FTP authentication, and turn the server off when finished.
- Never publish your Telegram API hash, login codes, session files, or other credentials in issues, screenshots, source code, or public commits.
- Do not upload private or copyrighted files unless you have the right to do so.

## Security

Please do not report vulnerabilities publicly with working credentials, session files, or private file links. Contact the maintainer privately through the GitHub profile if a private reporting channel is available.

## Compatibility

Android version requirements and supported device architectures should be confirmed in each release's notes. The v1.3 file supplied for this repository is labeled **32-bit**.

## License

No open-source license has been selected yet. Until a license is added, all rights remain with the copyright holder; public visibility does not automatically grant permission to modify, redistribute, or reuse the app.

## Disclaimer

Tele2Drive is an independent third-party application and is not affiliated with, endorsed by, or sponsored by Telegram. Telegram is a trademark of its respective owner.

## Support and contributions

- Report bugs using [GitHub Issues](https://github.com/1ovimani/Tele2drive/issues).
- Include your app version, Android version, device architecture, and clear reproduction steps.
- Never include passwords, API hashes, login codes, session data, or private Telegram links in a report.

---
## Developer

**Developer:** Md. Shariful Islam  
**GitHub:** [@1ovimani](https://github.com/1ovimani)  
**Facebook:** [facebook.com/ras.sharif](https://facebook.com/ras.sharif)

**YouTube:** [@kheyatori-2151](https://youtube.com/@kheyatori-2151)  
**Telegram:** [@msi_bg](https://t.me/msi_bg)
