<h1 align="center">Snagit 2025 - Screen Capture and Recording Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat&labelColor=161b22" alt="Version 2026.1"></p>
​
<p align="center"><i>Snagit 2025 - screen capture, screen recorder, screenshot annotation, tutorial video</i></p>

<p align="center"><img src="./assets/cover.png" alt="Snagit 2025 on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://gardner780.github.io/snagit-2025/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a scrolling capture mode that stitches long web pages and chat threads into a single tall image without manual overlap trimming.
* Fixed a crash when exporting annotated GIFs larger than 400 MB from the Share menu.
* Improved the OCR text extraction engine, reducing garbled characters on low-contrast and dark-mode captures.
* Removed the legacy "Snagit Editor Classic" toggle from Preferences, since the unified editor is now the only layout.
* Updated the bundled library of annotation stamps and callout arrows, and bumped the video encoder to the current Windows Media Foundation build.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2025.3.2 | 2025-11-18 | Scrolling capture, OCR accuracy, GIF export fix |
| 2025.3.1 | 2025-10-07 | Unified editor default, stamp library refresh |
| 2025.3.0 | 2025-08-26 | Video encoder update, dark-mode capture polish |
| 2025.2.1 | 2025-06-12 | Callout text wrapping, Share menu speed |
| 2025.2.0 | 2025-04-29 | Tagging panel, batch export presets |

## Core features

* Capture full screen, a single window, a region, or a scrolling page from a global hotkey.
* Record screen video with webcam overlay and microphone or system audio.
* Annotate captures with arrows, callouts, highlights, blur, step numbering, and stamps.
* Extract text from any capture with OCR and copy it straight to the clipboard.
* Apply saved themes so repeat captures keep consistent borders, shadows, and markup.
* Organize captures in the library with tags, favorites, and full-text search.
* Export to PNG, JPG, GIF, MP4, and PDF, or share directly to common destinations.
* Keep capture history and settings synced across machines through the Snagit account.

## Migration from previous versions
​
Snagit 2025 switches the library to a new indexed database format, so captures and tags from Snagit 2024 are imported on first launch but the older `.snaglib` folder is not read in place. The "Snagit Editor Classic" toggle is gone, and any custom toolbars tied to it are dropped; your custom themes, hotkeys, and export presets carry over unchanged. Video projects saved in the previous MP4 pipeline remain playable, though re-exporting them uses the new encoder settings.

Before upgrading, open Snagit 2024 and use File > Export > Backup Settings to write a backup `.zip` of your themes, hotkeys, and presets to a local folder. Install Snagit 2025, let the first-run migration finish, then use Preferences > Import Settings to pull anything the migration skipped. Keep the backup until you have confirmed captures, tags, and presets all appear in the new library.

## FAQ

### Can I keep using my Snagit 2024 hotkeys after upgrading?
​
Yes. Hotkey assignments are carried over by the first-run migration, and you can also restore them manually from a settings backup via Preferences > Import Settings.

### Where did the Snagit Editor Classic option go?

It was removed in 2025.3.1. The unified editor is now the only layout, and custom toolbars built for the classic layout are not carried forward.

### Does scrolling capture work in any application?

It works in browsers, chat clients, and most scrollable document windows. Apps that render content in a single canvas, such as some PDF viewers, may produce a partial stitch.

### Can I move my capture library to a new Windows PC?

Yes. Export a settings backup on the old machine, then install Snagit 2025 on the new one and point the library at the migrated folder during first-run setup.

## Notes

Snagit is a trademark of TechSmith Corporation. This page is an independent release-notes summary for Windows users and is not affiliated with or endorsed by TechSmith. Feature availability may vary by Windows build and license tier.

<!-- m:1ed1b2c222 -->

