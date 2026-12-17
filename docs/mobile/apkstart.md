# ApkStart (`RoutineMiku/apkstart`)

[ApkStart](https://github.com/RoutineMiku/apkstart) is an open-source Windows 10/11 x64 Android application runner that lets you double-click `.apk` (and `.apks` / `.xapk`) files in File Explorer and run Android apps as standalone desktop windows with native `.ico` icons, Start Menu shortcuts, and taskbar grouping.

MIT licensed for ApkStart's own Electron shell and tooling (Android Emulator, `adb`, and Google Play x86_64 system images are fetched from Google/GitHub on first setup under their own licenses).

---

## Summary

ApkStart pairs a zero-dependency Node/Electron host (`src/core/` implements custom ZIP, `AXML`, `ARSC`, PNG/ICO, `.lnk`, and ADB handling) with a self-contained **Android 14 (API 34) Google Play x86_64** QEMU runtime:

- **Native Windows Desktop Integration:** Registers `.apk` file association (`HKCU`, no admin needed), extracts app icons offline into multi-size `.ico` files, creates desktop + Start Menu shortcuts with per-app `AppUserModelID` taskbar grouping, and embeds the emulator surface (`SetParent`) into clean per-app portrait/landscape windows with persistent sizing and `F11` fullscreen.
- **Automatic Orientation & Tablet Layout:** Parses `AndroidManifest.xml` at install time to choose `720×1280` (`190dpi` = `606dp` tablet breakpoint) or `1280×720`, auto-grants runtime permissions, and retries/recovers crashed launches.
- **Self-Contained Runtime & ARM Compatibility:** Stores runtime components under `%APPDATA%\apkstart\runtime` (or ships them offline in full/MSIX packages), uses QEMU user-mode NAT without creating any Windows virtual NIC, supports ARM-only apps via API 34 `ndk_translation`, and syncs `%USERPROFILE%\ApkStartShared` ↔ `/sdcard/ApkStartShared` bidirectionally.
- **Zero Conflict with Existing Android Tooling:** Runs its own `adb` server on port **`5044`** (leaving standard `5037` free for Android Studio / `scrcpy`) and never touches MuMu, BlueStacks, LDPlayer, or WSA.

---

## Best For

- Running Android APKs (including split `.apks`/`.xapk` packages and ARM-only apps) directly from Windows File Explorer, Desktop, or Start Menu without managing a full emulator UI.
- Quickly launching and inspecting Android builds (such as Wrappli or Capacitor APKs) on Windows 10/11 x64 alongside existing Android Studio / `scrcpy` setups.
- Portable or offline Windows setups via the full portable `.zip`, NSIS installer, or Microsoft Store `.msix`.

## Avoid When

- You are on macOS, Linux, or Windows ARM64 (Windows 10/11 **x64** only).
- You need automated mobile UI testing suites (`appium-android.md`), multi-device CI farms, or apps with strict hardware/sensor/baseband anti-emulator checks.
- Disk/memory budgets are tight (full runtime + unpacked Android 14 image uses ~1.3 GB+ plus AVD storage, and optional idle pre-warming keeps ~1 GB RAM resident).

---

## Setup

### Prebuilt Windows Releases

Download from [GitHub Releases](https://github.com/RoutineMiku/apkstart/releases) (or [Gitee Releases](https://gitee.com/daily-miku/apkstart/releases)):

- **Full Portable (`ApkStart-v*-win64-full.zip`, ~830 MB / ~1.3 GB unpacked):** Unpack and run with emulator + system image included.
- **Installer (`ApkStart-v*-Setup.exe`, ~1.3 GB):** Full offline runtime with installer/uninstaller integration.
- **Lite Portable (`ApkStart-v*-win64-portable.zip`, ~96 MiB):** Downloads runtime components on first launch.
- **Microsoft Store (`ApkStart_<version>_x64.msix`):** Store-managed package with full runtime (must enable Windows Hypervisor Platform manually in Windows Features if needed, as Store apps cannot self-elevate).

To switch the UI from Simplified Chinese to English: **Settings → Interface Language → English** (the built-in manual remains Chinese-only).

### Build from Source

```powershell
npm install
npm start                    # Launches UI and completes runtime download/setup
npm run assoc:on             # Optional: register .apk double-click association (HKCU)

# Packaging targets
npm run pack                 # Lite portable -> dist/ApkStart-win64-portable/
node build/zip.js dist/ApkStart-win64-portable ApkStart-win64-portable.zip
npm run runtime              # Trim/xz-compress engine/ for full offline builds
npm run build:exe            # Full NSIS Setup.exe -> dist/release/
```

---

## Common Commands

```powershell
# Install or launch directly via CLI
ApkStart.exe C:\path\to\app.apk
ApkStart.exe --launch com.example.app

# Connect ADB to ApkStart's isolated server (port 5044, not 5037)
$env:ANDROID_ADB_SERVER_PORT = 5044
adb devices

# Enable Windows Hypervisor Platform (run as Administrator, then reboot)
dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart

# Run upstream tests
npm test                     # Offline unit + engine tests
npm run test:boot            # Real QEMU boot/disk/shutdown check with 61 MB Alpine guest
npm run selftest             # Live Android adb/freeform/shared-folder check (supports --apk)
```

---

## Project Integration

- **Files generated:** `%APPDATA%\apkstart\` (runtime, system images, AVDs, snapshots, `icons\<pkg>.ico`, `apps.json`), `%USERPROFILE%\ApkStartShared`, `.lnk` shortcuts, and `dist/` build artifacts.
- **Files committed:** This tool note and index entries in `README.md`, `QUICK_START.md`, and `MANIFEST.json`.
- **Files ignored:** `engine/`, `dist/`, downloaded runtime/system images, and local AVD storage.
- **Required docs updates:** `README.md`, `QUICK_START.md`, and `MANIFEST.json`.

---

## Lessons Learned

- **Enable `HypervisorPlatform`, not just `VirtualMachinePlatform`:** WSL2 uses `VirtualMachinePlatform`, while the Android Emulator requires **Windows Hypervisor Platform (`HypervisorPlatform`)** or Google's AEHD driver; software emulation falls back cleanly but boots in minutes instead of ~10–23 seconds.
- **Never run `adb connect` on port `5555`:** Use `$env:ANDROID_ADB_SERVER_PORT = 5044` with `adb devices` instead; connecting via `5555` on Play images triggers a blocking USB debugging authorization dialog over the app window.
- **Rebuild shortcuts after moving portable installs:** Moving the portable directory breaks `.lnk` target/icon paths; use **Settings → System Integration → Rebuild Shortcuts** to restore extracted app icons and taskbar grouping.
- **Use `node build/zip.js` for portable archives:** Standard PowerShell `Compress-Archive` produces archives ~5 MB larger (~100 MB+), exceeding Gitee's 100 MB file cap.

---

## Resources

- **GitHub Repository:** [RoutineMiku/apkstart](https://github.com/RoutineMiku/apkstart)
- **Releases:** [GitHub Releases](https://github.com/RoutineMiku/apkstart/releases) · [Gitee Releases](https://gitee.com/daily-miku/apkstart/releases)
- **Guides:** [`docs/preflight.md`](https://github.com/RoutineMiku/apkstart/blob/main/docs/preflight.md) · [`docs/drivers.md`](https://github.com/RoutineMiku/apkstart/blob/main/docs/drivers.md) · [`docs/I18N.md`](https://github.com/RoutineMiku/apkstart/blob/main/docs/I18N.md)
- **License:** MIT

---

## Status

Status: active development (v0.6.7 latest release)
Stars: 12,876 on GitHub
License: MIT
