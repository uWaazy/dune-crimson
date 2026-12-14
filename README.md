# Dune Crimson

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Playnite](https://img.shields.io/badge/Playnite-Desktop-ef4444.svg)](https://playnite.link/)

**English** · [Português (Brasil)](README.pt-BR.md)

![Dune Crimson Showcase — Dark, GTA 6 Vice & Light](Screenshots/preview-showcase.gif)

**Dune Crimson** is a modern Desktop theme pack for **Playnite**, forked from [Dune Rev](https://github.com/hugsyf/dune-rev) (originally [Dune](https://github.com/sakasakiking/Dune)). It brings **3 standalone theme variants** (**Dark**, **GTA 6 Vice**, and **Light**), native WPF glass blur with zero external material plugins, a floating auto-hide bottom dock, custom palette-matched gamepad icons, and first-class integration with my Playnite plugins ([YGP Playtime Sync](https://github.com/uWaazy/ygp-sync-playnite) and [Backloggd Sync](https://github.com/uWaazy/backloggd-sync-playnite)).

---

## Previews

### 1. Dune Crimson — Dark (Default)
Deep obsidian surfaces with crimson highlights inspired by [Your Gamer Profile](https://yourgamerprofile.com/).

| Details View & GameActivity | Grid View & Floating Dock |
|---|---|
| ![Dune Crimson Dark - Details](Screenshots/dark-details.png) | ![Dune Crimson Dark - Grid](Screenshots/dark-grid.png) |

| HowLongToBeat & SuccessStory |
|---|
| ![Dune Crimson Dark - HLTB & Achievements](Screenshots/dark-hltb.png) |

---

### 2. Dune Crimson — GTA 6 Vice
Diagonal purple-to-sunset-orange gradient, neon magenta accents, and Vice-styled gamepad icon.

| Details View | Grid View & Floating Dock |
|---|---|
| ![Dune Crimson GTA 6 Vice - Details](Screenshots/vice-details.png) | ![Dune Crimson GTA 6 Vice - Grid](Screenshots/vice-grid.png) |

---

### 3. Dune Crimson — Light
Frosted white surfaces, crisp dark typography, crimson action buttons, and full contrast across menus, lists, and plugin cards.

| Details View & Sync Panel | Grid View |
|---|---|
| ![Dune Crimson Light - Details](Screenshots/light-details.png) | ![Dune Crimson Light - Grid](Screenshots/light-grid.png) |

---

## Highlights

- **3 Native Theme Variants**: install all 3 `.pthm` files from the bundle ZIP (or pick your favorite) and switch anytime in **Settings > Appearance > Theme** — every color stays editable in **ThemeModifier** with accurate defaults per palette.
- **Native WPF Blur**: full-window blurred game backdrop with configurable blur radius and veil opacity, requiring no external material extension.
- **Floating Auto-Hide Bottom Dock**: when Playnite's sidebar is set to **Top** or **Bottom**, all sidebar shortcuts and plugin icons move into a centered floating capsule at the bottom edge that gently tucks away while browsing and reveals on hover.
- **Custom Theme Icons**: minimal flat gamepad icon tailored for each palette (white for Dark, sunset gradient for GTA 6 Vice, charcoal for Light).
- **Aligned Right Column**: Achievements, Sync, and Details line up cleanly with the summary cards in both Details and Grid views.
- **Multi-Language Support**: automatically follows Playnite's language (`en_US`, `pt_BR`, `es_ES`, `zh_CN`).

---

## Featured Integrations (My Plugins)

Dune Crimson includes a dedicated **Sync** panel in the right column built specifically for my Playnite extensions:

| Plugin | What it shows in Dune Crimson | Repository |
|---|---|---|
| **YGP Playtime Sync** | Live sync badge (`Synced`, `Waiting to send`, `Ignored`), account name, and total time sent to [Your Gamer Profile](https://yourgamerprofile.com/) | [uWaazy/ygp-sync-playnite](https://github.com/uWaazy/ygp-sync-playnite) |
| **Backloggd Sync** | Live link status (`Linked`, `Not linked`), account name, matched Backloggd title, and pending sync queue | [uWaazy/backloggd-sync-playnite](https://github.com/uWaazy/backloggd-sync-playnite) |

> The Sync panel only appears when at least one of these plugins is installed and connected, and can be toggled or switched to compact mode in **ThemeModifier**.

---

## Compatible Extensions

All extensions are optional — cards, tabs, and panels stay hidden automatically when an extension is not installed or has no data for the selected game.

| Feature | Extension | Repository |
|---|---|---|
| Sync status with Your Gamer Profile | **YGP Playtime Sync** | [uWaazy/ygp-sync-playnite](https://github.com/uWaazy/ygp-sync-playnite) |
| Sync status with Backloggd | **Backloggd Sync** | [uWaazy/backloggd-sync-playnite](https://github.com/uWaazy/backloggd-sync-playnite) |
| Achievements panel (unlocked first, then closest to 100%, click to open) | **SuccessStory** | [Lacro59/playnite-successstory-plugin](https://github.com/Lacro59/playnite-successstory-plugin) |
| Achievements summary card | **Playnite Achievements** | [Playnite Add-ons](https://playnite.link/addons.html) |
| Session history & performance charts | **GameActivity** | [Lacro59/playnite-gameactivity-plugin](https://github.com/Lacro59/playnite-gameactivity-plugin) |
| Completion time estimates | **HowLongToBeat** | [Lacro59/playnite-howlongtobeat-plugin](https://github.com/Lacro59/playnite-howlongtobeat-plugin) |
| System requirements check | **SystemChecker** | [Lacro59/playnite-systemchecker-plugin](https://github.com/Lacro59/playnite-systemchecker-plugin) |
| DLC catalog & ownership | **CheckDlc** | [Lacro59/playnite-checkdlc-plugin](https://github.com/Lacro59/playnite-checkdlc-plugin) |
| Interface, audio & subtitle languages | **CheckLocalizations** | [Lacro59/playnite-checklocalizations-plugin](https://github.com/Lacro59/playnite-checklocalizations-plugin) |
| Alternative backgrounds | **BackgroundChanger** | [Lacro59/playnite-backgroundchanger-plugin](https://github.com/Lacro59/playnite-backgroundchanger-plugin) |
| Personal screenshots gallery | **ScreenshotsVisualizer** | [Lacro59/playnite-screenshotsvisualizer-plugin](https://github.com/Lacro59/playnite-screenshotsvisualizer-plugin) |
| Theme customization (colors, blur, layout) | **ThemeModifier** | [Lacro59/playnite-thememodifier-plugin](https://github.com/Lacro59/playnite-thememodifier-plugin) |
| Game logos & videos | **Extra Metadata Loader** | [darklinkpower/PlayniteExtensionsCollection](https://github.com/darklinkpower/PlayniteExtensionsCollection) |
| Steam news & player count | **Steam News and Players Viewer** | [darklinkpower/PlayniteExtensionsCollection](https://github.com/darklinkpower/PlayniteExtensionsCollection) |
| Steam store reviews | **Review Viewer** | [darklinkpower/PlayniteExtensionsCollection](https://github.com/darklinkpower/PlayniteExtensionsCollection) |
| Duplicate copy selector | **DuplicateHider** | [Playnite Add-ons](https://playnite.link/addons.html) |
| Feature icons (controller, co-op, etc.) | **Library Management** | [Playnite Add-ons](https://playnite.link/addons.html) |
| Favorites, ratings, completion & banners | **ThemeExtras** | [Playnite Add-ons](https://playnite.link/addons.html) |

### Setup Notes
- **SuccessStory**: go to **Add-ons > Extension settings > Generic > SuccessStory > Appearance**, enable **Enable custom theme integration**, and restart Playnite.
- **Floating Bottom Dock**: set **Settings > Appearance > Layout > Sidebar position** to **Top** (or **Bottom**).
- **Segoe Fluent Icons**: recommended on Windows 10 if icons look missing ([Microsoft design resources](https://learn.microsoft.com/windows/apps/design/downloads/#fonts)).

---

## Installation

1. Go to the [Releases page](https://github.com/uWaazy/dune-crimson/releases).
2. Download either **`Dune-Crimson-All-3-Themes.zip`** (contains all 3 `.pthm` files) or any individual `.pthm`:
   - `Dune Crimson` (Dark)
   - `Dune Crimson - GTA 6 Vice`
   - `Dune Crimson - Light`
3. Double-click the `.pthm` file(s) to install them into Playnite.
4. Open **Settings > Appearance > Desktop theme**, choose your variant, and restart Playnite.

---

## Credits & License

- **Dune** by [sakasakiking](https://github.com/sakasakiking/Dune)
- **Dune Rev** by [hugsyf](https://github.com/hugsyf/dune-rev)
- **Dune Crimson** by [uWaazy](https://github.com/uWaazy)

Released under the [MIT License](LICENSE). Third-party extensions belong to their respective authors and are not bundled with this theme.
