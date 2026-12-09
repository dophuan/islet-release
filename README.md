# Islet

Islet is a macOS menu bar app: it hides the menu bar icons you don't need and keeps them one click away.

**Download:** [latest release](https://github.com/dophuan/islet-release/releases/latest) · **Website:** https://dophuan.github.io/islet-release/

## Install

1. Download `Islet-<version>.dmg` from the [latest release](https://github.com/dophuan/islet-release/releases/latest).
2. Open the DMG and drag **Islet** into **Applications**.
3. Open Islet. The first time, macOS may say it can't be opened, because Islet isn't notarized by Apple yet:
   open **System Settings › Privacy & Security**, scroll down and click **Open Anyway**.
4. Grant the permissions Islet asks for (Accessibility is needed to manage menu bar icons).

Updates are signed with the same certificate, so permissions you grant are kept when you update.

## Requirements

- macOS 14 or later.
- On **macOS 27**, icons are hidden per app (all of an app's icons hide together), using macOS's own menu bar controls.

## Contents of this repository

This repository hosts Islet's public downloads and website only; the source code is kept elsewhere.

- **Releases:** each version's DMG is attached to a [GitHub Release](https://github.com/dophuan/islet-release/releases).
- **Website:** `index.html`, served by GitHub Pages from the `main` branch (Settings › Pages › Deploy from branch `main` / root). It links to the latest release automatically.

## Publishing a new version

1. Build the DMG from the source repository: `bash scripts/build_dmg.sh` (output: `build/Islet-<version>.dmg`).
2. Create the release here and attach the DMG:

   ```bash
   gh release create v1.0.0 build/Islet-1.0.0.dmg -R dophuan/islet-release \
     --title "Islet v1.0.0" --notes "Download the DMG, open it and drag Islet to Applications."
   ```

## Local preview of the website

```bash
python3 -m http.server 8080
# open http://localhost:8080
```
