# Sonder Privacy Policy

**Last updated:** December 21, 2026  
**Contact:** `shantanupsingh20@gmail.com`

Sonder is a local-first personal journaling and reflection app. Your journal belongs to you and stays on your device by default.

## 1. Data Stored Locally on Your Device

All journal entries, titles, tags, moods, habits, tasks, locations you attach to entries, photos, videos, audio recordings, personal dictionary terms, and local search indexes are stored **locally on your device** in an encrypted SQLite vault protected by your passphrase and optional biometric unlock.

Sonder has **no ads**, **no ad SDKs**, and **no third-party analytics tracking**. We do not sell, rent, or read your journal contents.

## 2. Optional Cloud Integrations (Disabled Until You Enable Them)

Sonder works offline for core journaling. External services are used **only** when you explicitly sign in or configure them:

- **Google Sign-In & Google Drive Backup (optional):** If you connect Google Drive, Sonder stores your **encrypted** vault backups and encrypted media in your own Google Drive app storage (`drive.appdata`). Sonder cannot read your backup without your passphrase.
- **Live Sync Server (optional, user-configured):** Disabled by default in Play Store builds. If you choose to configure your own Supabase server in Settings, encrypted sync payloads are transmitted only to the server you control.
- **Speech-to-Text & AI Providers (optional, user-configured):**
  - **On-device Whisper:** Audio stays 100% on your phone.
  - **Your own PC Server:** Audio and text go only to the private LAN or Tailscale address you configure.
  - **Cloud STT / AI (OpenAI, Google Cloud, Gemini, Anthropic, DeepSeek, OpenRouter):** Used **only** if you enter your own API key / Google Cloud credentials and explicitly consent in Settings. Audio or dictated text is sent directly from your device to the provider you chose under their privacy policy.
- **Crash Diagnostics (optional, redacted):** If crash reporting (Sentry) is enabled in a build, only crash stack traces and non-personal technical metadata are sent. Journal content, audio, transcripts, passphrases, and API keys are never logged or transmitted.

## 3. Android Permissions Used

- **Microphone (`RECORD_AUDIO`):** Voice dictation inside Sonder, home-screen widgets, companion watch dictation, and the optional Sonder Voice overlay. Audio buffers are held in memory only during capture and zeroed after transcription.
- **Camera & Photos/Media (`CAMERA`, `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`):** Attaching photos and videos you explicitly capture or pick to your journal entries.
- **Location (`ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`):** Optional location tagging on journal entries and Life Map pins when you choose to attach a place.
- **Biometrics (`USE_BIOMETRIC`):** Unlocking your local vault using your device's biometric prompt.
- **Notifications & Exact Alarms (`POST_NOTIFICATIONS`, `USE_EXACT_ALARM`, `SCHEDULE_EXACT_ALARM`):** Optional daily journaling reminders and active dictation foreground status notifications.
- **Accessibility Service & Display Over Other Apps (`BIND_ACCESSIBILITY_SERVICE`, `SYSTEM_ALERT_WINDOW`) — optional:** Used **only** when you explicitly enable **Sonder Voice** (system-wide voice dictation overlay). It detects focused editable text fields, inserts your dictated text into the active box, and immediately hides on password fields, banking apps, and password managers. It never reads or transmits screen contents to any server, never records keystrokes, and can be disabled at any time in Android Settings.

## 4. Data Retention & Deletion

Because your journal lives on your device (and optionally in your own Google Drive), you have complete control:

- Export your data anytime via **Settings → Your Data → Export**.
- Delete individual entries or clear all local data by uninstalling Sonder.
- Delete cloud backups directly from your Google Drive or within Sonder Settings.

## 5. Changes to This Policy

If this policy changes materially, we will update the date at the top and note changes in app release notes. For questions or data inquiries, contact `shantanupsingh20@gmail.com`.
