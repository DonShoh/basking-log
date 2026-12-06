# Basking Log

A local-first desktop app for Windows that watches a turtle tank — or any aquarium / aquaterrarium — through a webcam or IP camera and keeps an activity log of what happens in it.

No cloud, no account, no telemetry: footage never leaves your network, and the journal stays in a folder on your PC.

**Кратко по-русски:** локальное приложение для Windows, которое по камере следит за аквариумом или акватеррариумом и ведёт журнал активности. Данные не уходят в облако и хранятся в папке на компьютере.

---

## Download

Latest installer: [Releases](../../releases) → `Basking.Log-Setup-0.1.0-beta-x64.exe`
Landing page with the same file: <https://basking-log.shox2498.workers.dev/>

- **Windows 10 / 11, x64.** The installer is per-user and does not need administrator rights.
- **A camera:** built-in or USB webcam, or an IP camera with an MJPEG / HLS stream (RTSP alone will not play in a browser-based renderer).
- Installer size: about 127 MB.

Each release lists the file size and its SHA-256, so the download can be checked:

```powershell
Get-FileHash Basking.Log-Setup-0.1.0-beta-x64.exe -Algorithm SHA256
```

## Install

1. Run the installer and follow the wizard.
2. **SmartScreen** may say “Windows protected your PC” — click **More info → Run anyway**.
3. **Smart App Control** (Windows 11) may block the app outright: the installer is not code-signed yet, which is what both warnings are about. There is no bypass button — switch it off in **Windows Security → App & browser control → Smart App Control**.
   - On current builds (24H2 / 25H2 with the March 2026 updates) it can be turned back on later.
   - On older builds the toggle is greyed out and switching it off is permanent.
4. Launch **Basking Log** from the Start menu.

The first screen asks for the interface language (English / Russian). Everything else is configured in **Settings**.

## What it does

- **Watches the tank.** Frame differencing on one or more cameras produces motion, visibility and obstruction signals — every logged event carries a confidence score instead of claiming certainty.
- **Understands zones.** Basking platform, water, feeding spot and other areas are drawn per camera, so the journal says *where* the animal was, not just that it moved.
- **Keeps a history.** Sessions with start, duration, zone and confidence; CSV export; automatic retention limits so the disk does not fill up.
- **Saves evidence.** A snapshot for each event, optionally a short clip.
- **Logs care.** Water changes, tank cleaning and feeding, with the tank volume taken from the pet profile.
- **Stays offline.** Cameras are read over your own network; nothing is uploaded anywhere.

## Where the data lives

`%APPDATA%\Basking Log` — the folder holds the journal, settings, zones and media. It survives uninstalling the app; **Settings → Data** can export everything into a single `.zip` and restore it later, or wipe it completely.

## Beta notes

- This is an early beta: the build stops working after **31 January 2027** and will ask to download a newer version.
- Detection is heuristic. It is meant to answer “what is the animal doing right now, roughly”, not to replace your eyes.
- The installer is unsigned, so Windows may warn — see the install steps above.

## Feedback

Bugs, ideas and camera models that do not work: <basking.log.app@gmail.com>

Source code is not public yet. This repository hosts release builds and their notes.
