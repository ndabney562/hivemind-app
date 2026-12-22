<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-light.svg">
  <img alt="HiveMind (Phone App)" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/banners/hivemind-app-dark.svg" width="100%">
</picture>

<br/>

<p><a href="https://ndabney562.github.io/hivemind-app/"><b>Open on iPhone</b></a> · <a href="#what-this-is">What This Is</a> · <a href="#how-it-works">How It Works</a> · <a href="#for-developers">For Developers</a> · <a href="https://github.com/ndabney562">← Noah Dabney</a></p>

</div>

## What This Is

**HiveMind (Phone App)** lets you use Apple Intelligence, Claude, and ChatGPT together from one clean iPhone screen—without paying for any middleman service.

- **Uses the apps you already have:** Connects directly to your own logins on your iPhone.
- **Private by design:** Your prompts stay on your phone and go straight to the AI app you choose.
- **5-minute setup:** Open the link in Safari, tap **Share → Add to Home Screen**, and add the free Apple Shortcut.

## Preview

<div align="center">
  <img src="docs/screenshots/hivemind-iphone-ui.jpg" width="320" alt="HiveMind dark-mode iPhone chat screen">
</div>

## How It Works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/hivemind-app-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/hivemind-app-light.svg">
  <img alt="How HiveMind (Phone App) works" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/diagrams/hivemind-app-dark.svg" width="100%">
</picture>


<a id="for-developers"></a>
<details>
<summary><b>For Developers — Technical Architecture, Setup &amp; Tests</b></summary>

<br/>

<img src="icons/icon-180.png" width="90" alt="HiveMind Phone App icon">

## Setup

Set it up in about 5 minutes by opening `https://ndabney562.github.io/hivemind-app/get.html` on your iPhone:

1. Open the site in Safari on your iPhone, then tap **Share › Add to Home Screen**.
2. Add the **HiveMind Phone** Shortcut: tap **Get the Shortcut** on [get.html](get.html), then **Add Shortcut** (or build it by hand with [shortcut.md](shortcut.md)).
3. In the app, go to **Settings › Your AIs** and tick the ones you have.

## Architecture

The PWA runs locally in Safari (`index.html`, `app.js`, `sw.js`) and routes prompts to your installed AI apps through Apple Shortcuts (`HiveMind Phone.shortcut`).

## Files

- `index.html`, `get.html`, `app.css`, `app.js`, `sw.js`, `manifest.webmanifest` — installable PWA shell and offline service worker.
- `phone.js`, `hm.js`, `setup.js`, `profile.js`, `templates.js`, `reuse.js` — phone routing, onboarding, profile settings, and prompt templates.
- `compare.js`, `judge.js`, `forecast.js` — side-by-side response comparison, judging, and forecasting helpers.
- `HiveMind Phone.shortcut`, [shortcut.md](shortcut.md) — Apple Shortcut package and manual build instructions.

</details>

## Connected Projects

- **HiveGrind (HiveMind AI)** — iPhone studio for social publishing and AI coaching · [**Try it**](https://ndabney562.github.io/hivegrind-site/) · [About](https://github.com/ndabney562/hivetempo-site)
- **Agent Builder** — Hatch a custom AI helper in 9 easy steps · [**Try it**](https://agent-builder.drapery-21-land.workers.dev) · [About](https://github.com/ndabney562/agent-builder)
- **HiveDesign** — Shared visual look for all Hive Apple apps · [About](https://github.com/ndabney562/hive-design)
- **HiveKit** — Shared sync engine for all Hive Apple apps · [About](https://github.com/ndabney562/hive-kit)

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-light.svg">
  <img alt="" src="https://raw.githubusercontent.com/ndabney562/ndabney562/main/assets/dividers/rule-dark.svg" width="100%">
</picture>

<sub><a href="https://github.com/ndabney562">Noah Dabney (@ndabney562)</a> · Brooklyn, NY</sub>

</div>
