# TurbowarpApkOffline

Builds the TurboWarp editor from source and wraps it in an Android project with Capacitor via GitHub Actions, with no local PC required.

## Workflow
- File: `.github/workflows/build-turbowarp-apk.yml`
- Trigger: manual (`workflow_dispatch`) from the **Actions** tab.
- Runner: `ubuntu-latest`, Node.js 20, and Java 17 (`actions/setup-java@v5`).
- Output: artifact `turbowarp-offline-apk` (`app-debug.apk`).

## Usage
1. Open **Actions** -> **Build TurboWarp Editor APK (Offline)**.
2. Click **Run workflow** and select the `main` branch.
3. Wait for the run to finish, then download the `.zip` from **Artifacts**.
4. Extract and install `app-debug.apk` on Android.

## Notes
- Building the editor depends on the current scripts in `TurboWarp/scratch-gui` and whether the output lands in `build/` or `dist/`.
- Because this is a debug APK, Android may ask for permission to install from unknown sources.
- Check TurboWarp component licenses before redistributing.
- You need to install ZArchiver to import sprite3 and projects.
- When you complete setting addons, leave the app and re-enter to return to the editor.
