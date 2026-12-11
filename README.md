# HiveMind (Phone App)

An iPhone web app that answers with the AIs already on your phone — Apple Intelligence, the Claude app, and the ChatGPT app — under your own sign-ins, with nothing leaving your phone except to those apps. **[Set it up on your iPhone](https://ndabney562.github.io/hivemind-app/get.html)**.

![PWA](https://img.shields.io/badge/Platform-iOS%20Safari%20PWA-D97706?style=flat-square&labelColor=0F172A)
![Shortcuts](https://img.shields.io/badge/Bridge-Apple%20Shortcuts-D97706?style=flat-square&labelColor=0F172A)
![Hosting](https://img.shields.io/badge/Hosting-GitHub%20Pages-D97706?style=flat-square&labelColor=0F172A)

<img src="icons/icon-180.png" width="90" alt="HiveMind Phone App icon">

## Setup

Set it up in about 5 minutes by opening `https://ndabney562.github.io/hivemind-app/get.html` on your iPhone:

1. Open the site in Safari on your iPhone, then tap **Share › Add to Home Screen**.
2. Add the **HiveMind Phone** Shortcut: tap **Get the Shortcut** on [get.html](get.html), then **Add Shortcut** (or build it by hand with [shortcut.md](shortcut.md)).
3. In the app, go to **Settings › Your AIs** and tick the ones you have.

## Architecture

The PWA runs locally in Safari (`index.html`, `app.js`, `sw.js`) and routes prompts to your installed AI apps through Apple Shortcuts (`HiveMind Phone.shortcut`).

```mermaid
flowchart LR
  PWA["HiveMind PWA (index.html & app.js)"] -->|"URL Scheme / Share"| Shortcut["HiveMind Phone Shortcut"]
  Shortcut -->|"Apple Intelligence"| Apple["On-Device Model"]
  Shortcut -->|"Claude App"| Claude["Claude"]
  Shortcut -->|"ChatGPT App"| ChatGPT["ChatGPT"]
  PWA -->|"Compare & Judge"| Eval["compare.js / judge.js / forecast.js"]
```

## Files

- `index.html`, `get.html`, `app.css`, `app.js`, `sw.js`, `manifest.webmanifest` — installable PWA shell and offline service worker.
- `phone.js`, `hm.js`, `setup.js`, `profile.js`, `templates.js`, `reuse.js` — phone routing, onboarding, profile settings, and prompt templates.
- `compare.js`, `judge.js`, `forecast.js` — side-by-side response comparison, judging, and forecasting helpers.
- `HiveMind Phone.shortcut`, [shortcut.md](shortcut.md) — Apple Shortcut package and manual build instructions.
