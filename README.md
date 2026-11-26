# JURA Clip releases

This repository holds **update files only** for JURA Clip, the offline AI shorts clipper for Windows. It has no source code.

JURA Clip's **Check for updates** button (This PC screen) reads `latest.json` from the newest release here. Nothing else in JURA Clip goes online.

## How updates work

1. In JURA Clip, open **This PC** and click **Check for updates**.
2. If a newer version is listed, click **Update now**. JURA Clip downloads the small update file, checks its SHA-256 fingerprint against `latest.json`, closes, and applies it.
3. Your licence, your shorts, your settings and the AI models are not touched.

The updater only installs over JURA Clip 3.x. It will not run while JURA Clip is open, never downgrades, and keeps the previous version as `resources\app.asar.bak`.

## Manual update

1. Download `JURA-Clip-Update-<version>.exe` from the latest release.
2. Optional: check that the file's SHA-256 matches the `.sha256` file in the release.
   PowerShell: `Get-FileHash .\JURA-Clip-Update-<version>.exe`
3. Close JURA Clip and run the update file.

## Rolling back

Close JURA Clip. In `%LOCALAPPDATA%\Programs\JURA Clip\resources`, rename `app.asar` to `app.asar.new`, then rename `app.asar.bak` to `app.asar`.

## Support

For help, email juraops.sa@gmail.com or use the support details in your JURA Clip client pack.
