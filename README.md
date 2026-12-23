<p align="center">
  <img src="docs/hero.jpg" alt="Sade TV Nature on a TV: your apps over a mountain lake" width="100%">
</p>

<p align="center">
  <a href="https://github.com/mecakmak/sade-tv-nature/releases/latest"><img src="https://img.shields.io/github/v/release/mecakmak/sade-tv-nature?style=flat-square&color=0a8ea6&label=release" alt="release"></a>
  <img src="https://img.shields.io/badge/Android%20TV-6.0%2B-3ddc84?style=flat-square" alt="Android TV 6.0+">
  <img src="https://img.shields.io/badge/size-533%20KB-7a3cf0?style=flat-square" alt="size: 533 KB">
  <img src="https://img.shields.io/badge/languages-6-25c5ff?style=flat-square" alt="languages: 6">
</p>

<p align="center">
  <a href="https://github.com/mecakmak/sade-tv-nature/releases/latest/download/Sade-TV-Nature.apk"><b>⬇ Download APK</b></a>
  &nbsp;·&nbsp; <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#performance">Performance</a> &nbsp;·&nbsp; <a href="README.tr.md">Türkçe</a>
</p>

## Why we made it

Many affordable TVs have about 1 GB of memory, and a home screen full of ads and recommendations makes them feel slow. Sade TV Nature shows only your apps, over a view worth looking at. *Sade* is Turkish for "plain".

## Highlights

| | |
|---|---|
| ⚡ **Fast** | Reacts to the remote in about 36 ms on a TV with 1 GB of RAM |
| 🪶 **Tiny** | 533 KB, plain Java, no libraries and no background service |
| 🏔️ **Beautiful** | Free landscape photos in seven themes, or a new one every day |
| 🗂️ **Yours** | Favorites, your own order, hidden apps, uninstalling |
| 🌍 **Six languages** | Follows the language of your TV, or choose one yourself |
| 🔄 **Up to date** | Finds, checks and installs new versions |
| 🚫 **Calm** | No ads, no account, no recommendations |

## Screenshots

| Settings | Wallpapers |
|---|---|
| ![Settings page](docs/settings.jpg) | ![Wallpaper gallery](docs/wallpapers.jpg) |
| **A short tour on first start** | **Every part explained in one sentence** |
| ![Tour of the menu](docs/tour.jpg) | ![Tour of the settings](docs/tour-settings.jpg) |

## Languages

English · Türkçe · Deutsch · Français · Español · Русский

![The home screen in all six languages](docs/languages.jpg)

The translations have not been reviewed by native speakers. [Corrections are welcome](https://github.com/mecakmak/sade-tv-nature/issues).

## Performance

Measured on an Onvo 42OV6000F: Android 13, 1 GB of RAM.

| What | Result |
|---|---|
| Moving from card to card, key press to drawn frame | **36 ms** |
| Drawing one frame of that movement | **3.4 ms** |
| Opening the menu | **38 ms** |
| Opening a page | **62 ms** |
| Cold start until everything is drawn | **0.9 s** |
| Memory in use after returning from other apps | **about 26 MB** |
| Download size (1.8.1) | **533 KB** |

<sub>\* Medians of a small number of runs with version 1.6.0. The time until the panel shows the frame is not included. Other TVs will differ.</sub>

How it stays fast: one custom view draws the whole screen, on TVs with little memory only the parts that changed are redrawn, and the wallpaper is prepared once at screen size.

## Supported TVs

| Device | Status |
|---|---|
| Onvo 42OV6000F (Android 13) | Tested with version 1.6.0 |
| Android TV 13 emulator | Tested with version 1.8.1 |
| Other TVs and boxes with **Android TV** or **Google TV**, Android 6 or later | Should work, not tested one by one |
| Amazon Fire TV | Not tested; Fire TV restricts replacing its home screen |
| Samsung (Tizen), LG (webOS), VIDAA, Roku | Not supported, these are not Android |

The brand does not matter, the system does. Did it work on your TV? [Tell us the model](https://github.com/mecakmak/sade-tv-nature/issues).

## Install

Requires Android 6 or later.

1. Download `Sade-TV-Nature.apk` from the [Releases page](https://github.com/mecakmak/sade-tv-nature/releases/latest) to a USB drive or directly to the TV.
2. Open it with a file manager. Allow this file manager to install unknown apps if Android asks.
3. Open Sade TV Nature. When you press HOME, choose it and select **Always**. Some TVs have this under Settings → Apps → Default apps → Home app.

Some TVs do not offer a choice. With [adb](https://developer.android.com/tools/adb) you can set it yourself:

```
adb shell cmd package set-home-activity tr.sadetv.nature/.Home
```

Do not remove the launcher that came with the TV. You need it to go back.

## Remote control

| Key | Action |
|---|---|
| Arrows | Move. Up from the first row opens the menu |
| OK | Open |
| Hold OK | Options: favorite, move, hide, app info, uninstall |
| Back | Close or return home |

## Updates

Once a day, while the home screen is visible, official releases look for a new version here. Android asks once for permission to let Sade TV install apps. After that, Android 12 and later normally install updates without asking, when you open another app. Older versions show a confirmation each time. You can turn automatic updates off, or check by hand, under Settings → Version and updates. Android only accepts updates signed with the same key as the installed app.

## Usage statistics

Official releases count the country, TV model, platform, Android and app version, language and memory size, with a random install number. The app explains this on first start, before anything is sent. You can turn it off there or in Settings, which also deletes the records. IP addresses, installed apps and what you watch are not recorded. Details: [PRIVACY.md](PRIVACY.md).

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/mecakmak/sade-tv-nature/issues) with your TV model and the app version from Settings → Version and updates.

## Terms

Sade TV Nature is free to use. The source code is not published. Please share the link to this page rather than the APK, so that everyone gets the official version.

## Credits

The built-in lake picture was generated with AI. Online wallpapers belong to their authors on [Wikimedia Commons](https://commons.wikimedia.org); the author and license are shown in the gallery and under Settings → Version and updates.

<sub>Photos in the gallery screenshot: Nikolaos Dresos (CC BY-SA 4.0), Jakub Hałun (CC BY 4.0), chensiyuan (CC BY-SA 4.0), John D. (CC BY 2.0), Jorge Franganillo (CC BY 4.0), Janusz Sobolewski (CC BY 2.0), Radek Kucharski (CC BY 2.0). App names and logos belong to their owners.</sub>
