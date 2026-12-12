<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-light.svg">
  <img alt="HiveMind (Phone App)" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-dark.svg" width="100%">
</picture>

<br/>

<p><a href="https://ndabney562.github.io/hivemind-app/"><b>Open App</b></a> · <code>JavaScript · iOS Safari PWA · Apple Shortcuts</code> · <a href="#connected-projects">Connected Projects</a> · <a href="https://github.com/ndabney562">← Noah Dabney</a></p>

</div>

> [!TIP]
> **TL;DR:** An installable iPhone Safari PWA that routes prompts to Apple Intelligence, Claude, and ChatGPT through Apple Shortcuts—with zero intermediary servers.

<br/>

<img src="icons/icon-180.png" width="90" alt="HiveMind Phone App icon">

## Setup

Set it up in about 5 minutes by opening `https://ndabney562.github.io/hivemind-app/get.html` on your iPhone:

1. Open the site in Safari on your iPhone, then tap **Share › Add to Home Screen**.
2. Add the **HiveMind Phone** Shortcut: tap **Get the Shortcut** on [get.html](get.html), then **Add Shortcut** (or build it by hand with [shortcut.md](shortcut.md)).
3. In the app, go to **Settings › Your AIs** and tick the ones you have.

## Architecture

The PWA runs locally in Safari (`index.html`, `app.js`, `sw.js`) and routes prompts to your installed AI apps through Apple Shortcuts (`HiveMind Phone.shortcut`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/hivemind-app-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/hivemind-app-light.svg">
  <img alt="hivemind-app workflow diagram" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/hivemind-app-dark.svg" width="100%">
</picture>

## Files

- `index.html`, `get.html`, `app.css`, `app.js`, `sw.js`, `manifest.webmanifest` — installable PWA shell and offline service worker.
- `phone.js`, `hm.js`, `setup.js`, `profile.js`, `templates.js`, `reuse.js` — phone routing, onboarding, profile settings, and prompt templates.
- `compare.js`, `judge.js`, `forecast.js` — side-by-side response comparison, judging, and forecasting helpers.
- `HiveMind Phone.shortcut`, [shortcut.md](shortcut.md) — Apple Shortcut package and manual build instructions.

<br/>

## Connected Projects

- **HiveMind AI (HiveTempo)** — HiveMind AI iOS app landing page & privacy docs · [**Live**](https://ndabney562.github.io/hivetempo-site/) · [Repository](https://github.com/ndabney562/hivetempo-site)
- **HiveDesign** — Shared SwiftUI design system for Hive apps · [Repository](https://github.com/ndabney562/hive-design)
- **HiveKit** — Shared Swift logic & Keychain token sharing · [Repository](https://github.com/ndabney562/hive-kit)
- **HiveMind Studio** — HiveMind Studio social publishing platform · [**Live**](https://ndabney562.github.io/hivemind-studio/) · [Repository](https://github.com/ndabney562/hivemind-studio)

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-light.svg">
  <img alt="" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg" width="100%">
</picture>

<sub>Part of <a href="https://github.com/ndabney562">Noah Dabney (@ndabney562)</a> · Editorial Engineering Studio</sub>

</div>
