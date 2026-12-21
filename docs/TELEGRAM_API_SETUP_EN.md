# Tele2Drive – Telegram API & Account Setup (English)

This guide explains how to obtain your own Telegram API ID and API Hash, enter them in Tele2Drive, and sign in with your Telegram account.

- App: Tele2Drive v1.3
- GitHub: https://github.com/1ovimani/Tele2drive
- APK Releases: https://github.com/1ovimani/Tele2drive/releases
- Official Telegram guide: https://core.telegram.org/api/obtaining_api_id

> **Important:** Tele2Drive is an independent third-party app, not an official Telegram app. Before entering API credentials or authorizing your Telegram account in a third-party app, make sure you trust the app. Never send your API Hash, login code, 2-Step Verification password, or session file to anyone.

## Part A — Obtain your API ID and API Hash

### Requirements
- An active Telegram account, signed in on an official Telegram app
- A web browser
- Internet access

### Step 1: Open Telegram's developer portal
Type this address into your browser: https://my.telegram.org

### Step 2: Sign in
1. Enter your Telegram phone number in international format. For Bangladesh, the format looks like `+8801XXXXXXXXX`; use your own number.
2. Press Next/Continue.
3. Check Telegram for the login confirmation code. The code may arrive as a Telegram service message; do not assume it will arrive by SMS.
4. Enter the code on the website and sign in.
5. Never share the code or your password.

### Step 3: Open API development tools
After signing in, select **API development tools**.

### Step 4: Create an application
Complete the application form. Example values:

| Field | Example |
|---|---|
| App title | Tele2Drive |
| Short name | Tele2DriveClient |
| URL | https://github.com/1ovimani/Tele2drive |
| Platform | Android |
| Description | Telegram-based cloud storage and file manager for Android |

Complete the fields shown by Telegram. If the short name is rejected, follow the validation message shown on the portal. Press **Create application**.

### Step 5: Save your credentials securely
The application details page displays:
- **App api_id** — a numeric application identifier
- **App api_hash** — a secret application hash

Store both in a secure password manager or another private location. Never publish the API Hash in GitHub, screenshots, public chats, social posts, or support issues.

**Note:** Telegram currently allows one api_id to be associated with each phone number. If you have already registered an application, check API development tools for the existing credentials rather than repeatedly creating new apps.

## Part B — Enter your API credentials in Tele2Drive

1. Open Tele2Drive.
2. If the setup/login screen asks for API ID and API Hash, enter the values you obtained.
3. Do not add extra spaces or quotation marks.
4. Tap the button shown by the app, such as Continue, Save, or Connect.
5. If the app rejects the credentials, note the exact error message. Do not send your API Hash to anyone.

> Screen layouts and button labels can differ by app version. This guide does not claim a specific button exists unless it is visible in your installed version.

## Part C — Sign in with your Telegram account

1. After saving the API credentials, if the app asks for a phone number, enter your own Telegram number in international format.
2. Telegram will provide a login code. Enter it yourself in the appropriate field inside Tele2Drive.
3. If Two-Step Verification (2FA) is enabled, the app may ask for your additional password. Enter it only on the genuine Tele2Drive login screen on your own device.
4. Follow the remaining in-app instructions after successful authorization.

Never share your login code, 2FA password, or session file with anyone, including people claiming to provide support.

## Part D — Private storage channel

If Tele2Drive asks you to create or select a storage channel:
1. Follow the instructions shown in the app.
2. Keep the channel private unless you intentionally need public sharing.
3. If the app requests channel administrator permissions, read the permission screen carefully and grant only the permissions needed for the feature.
4. Anyone who obtains a channel or file-sharing link may be able to access its content. Be careful when sharing sensitive files.

The exact channel-creation screens and required permissions have not been independently verified in this documentation; follow the screens in your installed app.

## Security and privacy

- Keep your API Hash secret. Telegram treats it as a secret; a published or abused API ID may become unusable.
- Never share login codes or your 2FA password.
- Session data is highly sensitive and can grant account access. Never commit it to GitHub or send it to another person.
- Before entering credentials, verify how your app build stores and protects them. The project description mentions encrypted storage, but you should verify the implementation in the build you use.
- Do not sign in to your primary Telegram account in an APK you do not trust.
- Use Telegram's API in compliance with Telegram's Terms of Service. Spam, flooding, or platform abuse may lead to account restrictions or bans.
- A private channel or file-sharing link can grant access to content. Revoke links when no longer needed.
- Use FTP only on trusted Wi-Fi networks and turn it off when finished.

## Troubleshooting

| Error | What to check |
|---|---|
| API_ID_INVALID | Check that the api_id was copied correctly |
| API_HASH_INVALID / credentials rejected | Check that your own API Hash was copied correctly |
| API_ID_PUBLISHED_FLOOD | The API ID may have been published or abused; follow Telegram's guidance |
| PHONE_NUMBER_INVALID | Use international phone-number format |
| PHONE_CODE_INVALID | Use the latest login code; an older code may have expired |
| SESSION_PASSWORD_NEEDED | Your account requires its 2-Step Verification password |
| PHONE_NUMBER_FLOOD / FLOOD | Stop requesting codes repeatedly and wait for Telegram's limit to reset |
| Login stuck | Check internet access, device time, app version, and Telegram service status |

When reporting an issue, include the error code, Tele2Drive version, Android version, and device architecture. Do not include your API Hash, login code, phone number, password, session file, or private channel link.

## Official references
- Telegram: https://core.telegram.org/api/obtaining_api_id
- Telegram API: https://core.telegram.org/api
- User Authorization: https://core.telegram.org/api/auth
- Telegram API Terms: https://core.telegram.org/api/terms

---
**Tele2Drive Developer:** Md. Shariful Islam  
**GitHub:** https://github.com/1ovimani
