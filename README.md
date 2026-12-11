<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-light.svg">
  <img alt="HiveMind (Phone App)" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-dark.svg" width="100%">
</picture>

<br/>

<p><a href="https://ndabney562.github.io/hivemind-app/"><b>Open App</b></a> · <code>JavaScript · iOS Safari PWA · Apple Shortcuts</code> · <a href="#connected-projects">Connected Projects</a> · <a href="https://github.com/ndabney562">← Noah Dabney</a></p>

</div>

<br/>

<br/>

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

<br/>

## Connected Projects

<table width="100%">
  <tr>
    <td width="50%" valign="top"><b>HiveMind AI (HiveTempo)</b><br/><sub>HiveMind AI iOS app landing page & privacy docs</sub><br/><a href="https://ndabney562.github.io/hivetempo-site/"><b>Live</b></a> · <a href="https://github.com/ndabney562/hivetempo-site">Repository</a></td>
    <td width="50%" valign="top"><b>HiveDesign</b><br/><sub>Shared SwiftUI design system for Hive apps</sub><br/><a href="https://github.com/ndabney562/hive-design">Repository</a></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>HiveKit</b><br/><sub>Shared Swift logic & Keychain token sharing</sub><br/><a href="https://github.com/ndabney562/hive-kit">Repository</a></td>
    <td width="50%" valign="top"><b>HiveMind Studio</b><br/><sub>HiveMind Studio social publishing platform</sub><br/><a href="https://ndabney562.github.io/hivemind-studio/"><b>Live</b></a> · <a href="https://github.com/ndabney562/hivemind-studio">Repository</a></td>
  </tr>
</table>

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-light.svg">
  <img alt="" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg" width="100%">
</picture>

<sub>Part of <a href="https://github.com/ndabney562">Noah Dabney (@ndabney562)</a> · Editorial Engineering Studio</sub>

</div>
