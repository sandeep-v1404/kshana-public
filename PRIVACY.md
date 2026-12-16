# Kshana Privacy Policy

_Last updated: 16 December 2026 (version 1.1.0)_

Kshana is a browser extension that replaces your new tab page with a wellness dashboard. This policy explains what data Kshana handles and where it goes.

**In short:** your data stays on your device, unless you choose to back it up to your own Google Drive. Kshana has no account, no server, no analytics and no ads, and it never sells or shares your data.

## Data Kshana stores

Kshana saves the following in your browser's extension storage (`chrome.storage`) on your device:

- Settings and preferences, such as reminder intervals, theme, focus block list and dashboard layout.
- What you log: water, mood, journal entries, tasks, sleep and quests.
- Activity summaries: focus sessions, breaks taken, posture scores and check-in history, streaks and achievements.
- **Screen time:** the number of minutes spent on each website, keyed by domain name (for example `youtube.com`). Kshana does not record page addresses, page titles or page content.
- A calendar link and your Claude API key, if you add them.

If Chrome sync is on, your **settings** sync between your own browsers through your Google account. Everything else stays in local storage on the device.

You can delete all data at any time by removing the extension, or by clearing data from Kshana's settings.

## Backups

Backups contain the data above, **except your Claude API key and calendar link**, which never leave the device you entered them on.

- **Restore points (always on):** once a day Kshana saves a copy inside the extension on your device. The last 7 are kept. They are deleted when you erase your data or remove Kshana.
- **Google Drive (optional, off by default):** if you click "Connect" under Settings → Backup and approve Google's consent screen, Kshana saves a daily copy to the hidden app-data folder of **your own** Google Drive. Kshana asks only for the `drive.appdata` permission, which lets it see and manage the files it created there and nothing else in your Drive. The last 10 copies are kept. The developer of Kshana has no access to your Drive or your backups: they go straight from your browser to Google. You can delete them with "Delete all backups from Drive", disconnect at any time, or remove Kshana's access in your Google Account under Security → Third-party connections.
- **Backup files (optional):** you can download a backup file yourself, or let Kshana save one to your Downloads folder once a week (the last 4 are kept).

Kshana's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Data from your Google Drive is used only to restore your own Kshana backups, is never transferred to anyone else, and is never used for advertising.

## Camera (posture check-ins)

Posture check-ins are **off by default**. If you turn them on and allow camera access:

- The camera turns on for about 2 seconds at the interval you choose, then turns off.
- Frames are analysed **in memory, on your device**, by a pose model that runs inside the extension. They are never saved, uploaded or shown to anyone.
- Only the resulting posture score and status (for example "good" or "slouching") are kept, in local storage.
- Check-ins are skipped while you're idle, while your screen is locked, during calendar meetings and while a video-call site is open.

## Network requests

Kshana makes only these network requests:

| Request | When | What is sent |
| --- | --- | --- |
| Download the posture model from `storage.googleapis.com` (Google's MediaPipe model host) | Once, when you first turn on posture check-ins; cached afterwards | A standard file download. No personal data. |
| Fetch your calendar from the ICS or webcal link you entered | Periodically, only if you add a link | A request to that link. No other data. |
| Call the Claude API at `api.anthropic.com` | Only if you add your own API key and use the AI coach | A short summary of your day and week (water, focus, mood, movement, breathing, sleep targets, quests, streak) and your message to the coach. Anthropic's privacy policy applies to this data. |
| Back up to Google Drive via `www.googleapis.com` | Once a day, only if you connect Google Drive | Your backup file, to the app-data folder of your own Drive. Google's privacy policy applies. |

If you use the coach with Chrome's built-in AI model instead, it runs on-device and sends nothing.

## Website access

Kshana installs with **no access to websites**. It asks for access only when you turn on a feature that needs it, and you can remove it at any time in `chrome://extensions`:

- **All sites**, if you choose reminders "in page" or turn on mindful pauses or doomscroll check-ins. This lets Kshana show reminder cards on the page you're reading, inside an isolated frame that doesn't read or change the page.
- **Your calendar's domain**, if you add a calendar link, so Kshana can download that feed.

Blocking sites during focus and counting time per domain use the `declarativeNetRequest` and `tabs` permissions and work without website access.

Kshana does not read, collect or send the content of web pages, form inputs, cookies or browsing history.

## Children

Kshana is not directed at children under 13 and does not knowingly collect their data.

## Changes

If this policy changes, the new version will be posted here with a new "Last updated" date.

## Contact

Questions or requests: open an issue at https://github.com/sandeep-v1404/kshana-public/issues.
