# TurboWarp APK Offline

Automated Android APK build of **TurboWarp**, designed to run **offline** using **Capacitor 6** and **GitHub Actions**.

## Features

- **Offline editor:** Loads the editor, blocks, stage, and local `.sb3` projects without an internet connection.
- **Automated builds:** GitHub Actions (`ubuntu-latest`) clones the source, runs `npm run webpack`, and builds the APK with Gradle.
- **Android 13+ icon handling:** Removes `mipmap-anydpi-v26` and generates `mipmap-*` assets with `ffmpeg` to prevent default icon overrides.
- **Automated releases:** Publishes compiled APKs to **Releases** with `softprops/action-gh-release`.

## Download & Install

1. Open the **Releases** section of this repository.
2. Download the latest `.apk`.
3. Install it on your Android device (allow installs from unknown sources if prompted).

## Notes

- You need another file explorer (**ZArchiver** is recommended) to import `.sprite3` and `.sb3` files.
- To apply addons, leave the app, swipe it away / dismiss it from the recents / open-apps history, and re-enter to return to the editor.
- Some addons inject fixed UI labels (such as block counters or search bars) regardless of the global editor language setting.
- Footer and external links (such as *Credits*, *TurboWarp Desktop*, *Documentation*, or *View studio on Scratch*) open in the system browser; the editor itself remains offline.
- You can't save projects

## How It Builds

1. Clones the TurboWarp source repository and installs dependencies.
2. Runs `npm run webpack` to build the static web bundle.
3. Syncs the bundle into Android via **Capacitor 6**.
4. Deletes `mipmap-anydpi-v26` and generates icon sizes using `ffmpeg`.
5. Compiles the APK (`assembleDebug`) and uploads it to **Releases**.

## Disclaimer

Not officially affiliated with **TurboWarp**, **Scratch**, or the **Scratch Foundation**.
