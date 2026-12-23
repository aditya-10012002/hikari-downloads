# Hikari downloads

Hikari is a photo editor I built for my own travel photos, and this is where you can download it for **Windows** and **Android**.

The source code is in a private repository. This repo only holds the latest Windows installer and Android APK.

![Hikari in use: changing white balance and exposure, previewing presets, then a split before and after](docs/hikari.gif)

## What it does

- **Catalogue:** import photos, folders or camera RAW files (CR2, CR3, NEF, ARW, RAF, ORF, RW2, DNG and more), then rate, flag, label and sort them.
- **Edit:** light, tone curve, colour mixer, colour wheels, detail, lens corrections, crop, spot healing, all on the graphics card. Your originals are never changed.
- **Masks:** linear and radial gradients, a brush, and colour or brightness ranges.
- **Presets:** Hikari's own looks, which you try on before keeping, with an Amount slider from 0 to 100. Import your own `.cube` LUTs, or save an edit as one.
- **Export:** a one-tap export in the original format with all camera details kept, or a custom export to JPEG, PNG, WebP or TIFF.

Everything stays on your device. Nothing is uploaded.

![Hikari's Windows app editing a Sony RAW file](docs/desktop-raw.png)

## Download

Version 0.4.0:

| | Download | SHA-256 |
|---|---|---|
| **Windows** 10 or 11, 64-bit | [Hikari-Setup-0.4.0.exe](../../raw/main/Hikari-Setup-0.4.0.exe) (79 MB) | `876be2c2…a250d5` |
| **Android** phone or tablet | [Hikari-Android-0.4.0.apk](../../raw/main/Hikari-Android-0.4.0.apk) (4.5 MB) | `06b43c74…5d59ce` |

### Windows

Run the installer. It installs for your Windows user and adds Hikari to the Start menu and the desktop.

The installer isn't signed with a paid code-signing certificate, so SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.

### Android

Download the APK on your phone and open it. Android asks once whether your browser or file manager may install apps; allow it. Play Protect may say it doesn't recognise the app, because it isn't from the Play Store.

![Hikari on a phone: the library, the Light tab and the Colour tab](docs/phone.png)

## A closer look

![Library grid with ratings, flags, colour labels and the info panel](docs/library.png)

![Edit view with the tabbed adjustment panels and presets](docs/edit.png)

![A linear gradient mask darkening the sky](docs/masks.png)

![Crop tool with the rule-of-thirds grid and a rotated frame](docs/crop.png)

![Export dialog](docs/export.png)

## Good to know

- These builds don't include the film-emulation LUT packs from my personal copy, because those packs aren't mine to share. Import any `.cube` LUT you own and it sits with the presets.
- Google Photos import needs your own Google Cloud client ID. The app walks you through it.
- Found a problem? Open an [issue](../../issues).
