<h1 align="center">Homarr Glass</h1>
<p align="center"><b>A blue liquid-glass theme for <a href="https://homarr.dev">Homarr</a> 2.x &mdash; with a full dark <i>and</i> light mode.</b></p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-1f86d6?style=flat-square">
  <img alt="Homarr 2.x" src="https://img.shields.io/badge/Homarr-2.x-38a0e8?style=flat-square">
  <img alt="Dark and light" src="https://img.shields.io/badge/mode-dark%20%2B%20light-0a3454?style=flat-square">
  <img alt="Pure CSS" src="https://img.shields.io/badge/pure-CSS-5ec4f5?style=flat-square">
</p>

<p align="center"><img src="screenshots/hero.png" alt="Homarr Glass - dark and light" width="100%"></p>

## Features

- **Liquid-glass look**: frosted, blurred, rounded tiles with soft highlights, in a deep-blue palette.
- **Two complete modes**: a luminous dark mode and a calm, high-contrast light mode (navy text on frosted blue-grey glass, no harsh white).
- **Covers the whole UI**, not just the dashboard: board tiles and containers, edit mode and edit panels, modals, the Spotlight search, the admin area, the theme editor and the custom-widget builder.
- **Pure CSS, no build step, no JavaScript.** One file, loaded with a single line.
- **Safe to try**: remove one line and you are back to stock Homarr.

## Screenshots

| Dark | Light |
| :---: | :---: |
| <img src="screenshots/dashboard-dark.png"> | <img src="screenshots/dashboard-light.png"> |
| <img src="screenshots/spotlight-dark.png"> | <img src="screenshots/spotlight-light.png"> |

## Installation (about 1 minute)

1. In Homarr, open **Manage &rarr; Settings &rarr; Theme** (<code>/manage/settings/theme</code>).
2. Click **Custom CSS** and paste this single line:

~~~css
@import url("https://cdn.jsdelivr.net/gh/XatgXV/homarr-theme@main/theme.css");
~~~

3. Click **Save theme**. Done &mdash; reload the page.

> **Tip &ndash; pin a version.** <code>@main</code> always follows the latest changes (jsDelivr may cache it for up to a few hours). For a stable, never-changing look, pin a release tag or a commit instead, e.g. <code>@v1.0.0</code> or <code>@&lt;commit-sha&gt;</code>.

### Recommended theme settings

In the same Theme editor:

| Setting | Value |
| --- | --- |
| Primary accent | <code>#1f86d6</code> |
| Secondary accent | <code>#38a0e8</code> |
| Body font | <code>Inter, "SF Pro Display", system-ui, -apple-system, sans-serif</code> |

### Switching between dark and light

Use Homarr's own colour-scheme switch (your avatar menu, or the Light/Dark toggle in the theme editor). The theme follows it automatically &mdash; light mode only activates when Homarr is in light mode, so dark mode is never affected.

### Offline / self-hosted

Don't want a CDN? Download <a href="theme.css">theme.css</a> and paste its **full content** into the Custom CSS box instead of the <code>@import</code> line.

## Compatibility

- Homarr **2.x** (Mantine 7 based). Tested on a self-hosted instance with: clock, weather, calendar, notebook, system health, Docker containers, media server, media requests, download clients, indexer manager, app tiles, custom widgets.
- Homarr 1.x uses a different markup and is **not** supported.
- Class names in Homarr can change between releases; if something looks off after an update, please open an issue with a screenshot.

## Troubleshooting

- **Nothing changed**: hard-refresh (Ctrl+F5) and check that the line is saved in Custom CSS. A content blocker may also block <code>cdn.jsdelivr.net</code>.
- **Still seeing an old look**: you are probably on a cached <code>@main</code>; pin a commit sha or wait for the CDN cache to refresh.
- **A widget has an unreadable colour**: open an issue with a screenshot and the widget name.

## Contributing

Issues and pull requests are welcome &mdash; especially screenshots of widgets that don't look right yet.

## Disclaimer

This is an unofficial community theme, not affiliated with the Homarr project.

## Credits

Designed by [XatgXV](https://github.com/XatgXV), **featuring [Claude](https://claude.ai) by Anthropic** as the co-designer and CSS pair-programmer.

## License

[MIT](LICENSE)

---

## Version française

**Homarr Glass** est un thème bleu « liquid glass » pour Homarr 2.x, avec un mode sombre et un mode clair complets.

**Installation** : dans Homarr, *Gérer → Paramètres → Thème*, clique sur **CSS personnalisé**, colle la ligne <code>@import</code> ci-dessus, puis **Sauvegarder le thème**. Pour une version stable, remplace <code>@main</code> par <code>@v1.0.0</code>.
