<div align="center">

<img src="assets/icon-128.png" alt="Kshana icon" width="96" height="96" />

# Kshana

**क्षण · "a moment"**

A new tab that looks after you: focus sessions, posture and eye breaks, and a small companion that grows with your habits.

</div>

---

Kshana replaces Chrome's new tab page with a calm dashboard that changes with the time of day. Every tab you open is a moment to drink water, check your posture, breathe, or get back to the one thing you meant to do.

Your data stays on your device. There is no account, server or analytics.

<p align="center">
  <img src="assets/1-dashboard-day.png" alt="Kshana dashboard in the morning" width="49%" />
  <img src="assets/5-dashboard-night.png" alt="Kshana dashboard at night" width="49%" />
  <img src="assets/2-focus.png" alt="Focus session and widgets" width="49%" />
  <img src="assets/4-insights.png" alt="Weekly insights" width="49%" />
  <img src="assets/3-stretch.png" alt="Stretch routine with animated demo" width="49%" />
</p>

## Features

**Focus**
- Pomodoro-style focus sessions. Distracting sites are blocked while a session runs.
- Ambient soundscapes and a gentle chime when a session ends.
- Zen mode: a full-screen clock and your current intention, nothing else.

**Body**
- **Posture check-ins.** The camera turns on for about 2 seconds every few minutes, reads your posture on-device with MediaPipe, then turns off. Check-ins skip themselves when you're away, the screen is locked, or you're in a call.
- **Eye care.** 20-20-20 reminders with a guided rest screen.
- **Movement.** Short stretch routines with animated demos: neck rolls, shrugs, chest opener, twists, cat-cow, wrists, calves and palming.
- **Breathing studio.** Box, 4-7-8, coherent breathing and the physiological sigh, with a paced visual.
- **Hydration and sleep** tracking.

**Mind**
- Mood weather, a gratitude journal and daily quests.
- An AI coach that runs on-device with Chrome's built-in model, or on Claude with your own API key.
- Insights: weekly trends for focus, mood, water, screen time and posture.

**Companion**
- A pet (Mochi, Sprout or Ember) that levels up, unlocks achievements and keeps your streak as you look after yourself.

**Everywhere**
- A customizable bento dashboard: drag tiles, pick sizes, show or hide widgets.
- A side panel, a command palette (`⌘K` / `Ctrl+K`) and keyboard shortcuts:

  | Shortcut | Action |
  | --- | --- |
  | `Alt+Shift+S` | Open the side panel |
  | `Alt+Shift+W` | Log a glass of water |
  | `Alt+Shift+F` | Start or pause focus |
  | `Alt+Shift+B` | Open the breathing studio |

- Calendar agenda from any ICS or webcal link. Reminders pause during meetings.
- Quiet hours, reduced motion and light/dark themes that follow the sky.
- **Backups:** a daily restore point on your device, an optional daily copy in your own Google Drive, and an optional weekly file in Downloads.

## Install

**Chrome Web Store:** coming soon.

**Pre-built (Chrome, Edge, Brave):**

1. Download [**dist.zip**](./dist.zip) and unzip it.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and select the unzipped folder.
4. Open a new tab.

## Privacy

- All data stays in `chrome.storage` on your device. Settings sync through your Chrome account if Chrome sync is on.
- Camera frames are processed in memory and never stored or sent anywhere. Only a posture score is kept.
- Kshana connects to the network only to download the posture model once, fetch a calendar link you add, call the Claude API if you add your own key, and back up to your own Google Drive if you connect it.
- Backups never include your Claude API key or calendar link.

Full policy: [PRIVACY.md](PRIVACY.md).

## Permissions

| Permission | Why |
| --- | --- |
| `storage` | Saves your settings, habits and history on your device |
| `alarms` | Schedules reminders, focus timers and posture check-ins |
| `notifications` | Shows break and hydration reminders |
| `tabs` | Measures time per site for screen-time insights; detects open call tabs to pause the camera |
| `idle` | Pauses reminders and check-ins when you're away or the screen is locked |
| `offscreen` | Plays soundscapes and takes posture snapshots without a visible tab |
| `sidePanel` | The companion side panel |
| `declarativeNetRequest` | Blocks the sites you choose during focus sessions |
| `scripting` | Adds the reminder-card layer to web pages, only after you allow site access |
| `favicon` | Shows site icons in quick links and screen time |
| `identity` | Signs in to Google for Drive backup, only in builds with a Google client ID |

Kshana asks for **no website access when you install it**. Two features ask when you turn them on:

| Optional access | Asked when | Why |
| --- | --- | --- |
| All sites | You choose "In page" reminders, or turn on mindful pauses or doomscroll check-ins | Draws gentle cards on the page you're reading. Without it, reminders arrive as system notifications. |
| Your calendar's domain | You save a calendar link | Downloads your calendar feed for the agenda and meeting-aware breaks |
| Downloads | You turn on weekly backup files | Saves a backup to Downloads › Kshana backups once a week |

## Credits

Built on [chrome-extension-boilerplate-react-vite](https://github.com/Jonghakseo/chrome-extension-boilerplate-react-vite) by Seo Jong Hak (MIT). Posture detection uses [MediaPipe](https://developers.google.com/mediapipe) (Apache 2.0).

## License

MIT
