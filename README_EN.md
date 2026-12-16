# VivoCameraUnlock

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An **LSPosed module for the vivo X300 (PD2509 / V2509A），vivo X300Pro（PD2502 / V2502A）, Android 17, Camera 16.3.2.62/16.3.2.42** that re-enables several hidden or restricted camera features without modifying the camera APK. Since v1.2, **HEIF is completely removed/disabled**.

> For personal study, research and tinkering only. Use at your own risk. Not affiliated with vivo.

## Features (v1.2)

| Feature | Description | Default |
|---|---|---|
| Classic movie filter | Adds `classicmovie` to the photo filter lists | On |
| 5-second Live Photo | Forces Live Photo duration to 5 s | On |
| Log LUT burn-in | Enables the LUT panel / LUT temp button and real-time LUT burn in Pro video (`video_advanced`) | On |
| Pro video | Adds `video_advanced` to "More", sets advanced module version 4, skips first-enter flow | On |
| Style import/share | Enables color-style import/share (`isSupportImportAndShareForBIT`) | On |
| Live Photo all-zoom | Enables all-focal-length zoom for Live Photo | On |
| AI 200MP (experimental) | Opens AI 200MP / AI enhance flags (`isSupportAI200MP`, `isSupport200MP`) | On |
| Front camera algo off | Disables AI scene/HDR/night/beauty/face-distortion/blur processing for the front camera only | **Off** |
| Config sync | Saves switches to a JSON readable by the camera process via root | — |
| Diagnostics | In-app "View camera log" button (root logcat) | — |
| **HEIF** | **Completely disabled**: no module toggle/hook; `isSupportHeifEncode` forced `false`, HEIF setting forced off | Forced off |

## Environment

- Tested on: **vivo X300 (V2509A / PD2509)**, Android 17, Camera 16.3.2.42
- LSPosed (Zygisk or KernelSU/SukiSU) with root
- Module app (`com.vivo.camera.unlock`) needs root for config sync and log viewing
- Other devices/versions are untested

## Install

1. Download `VivoCameraUnlock-v1.2.apk` from Releases (or build it yourself).
2. Install the APK.
3. Enable the module in LSPosed and tick the scope **Camera (`com.android.camera`)**.
4. Reboot the phone (recommended).
5. Open the module app, tick switches, tap **Save config** (grant root), then force-stop the camera and reopen it.

## Build

Windows + PowerShell + JDK 17 + Android SDK build-tools 34.0.0 + platform 34 + `xposed-api-82.jar` (see `tools/README.md`):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\build_module.ps1 `
    -SrcDir .\module -OutApk .\build\VivoCameraUnlock.apk -ToolRoot .\tools
```

## Troubleshooting

- If nothing works: check switches → Save config (look at the toast) → LSPosed enabled + scope → reboot → open the in-app **View camera log (diagnostic)**. If there is no `VivoCamUnlock` line at all, the module is not loaded in the camera process.
- Known limitations, technical notes and Chinese docs: see `README.md`, `docs/TECHNICAL.md`, `CHANGELOG.md`.

## License

MIT © 2026 VivoCameraUnlock contributors
