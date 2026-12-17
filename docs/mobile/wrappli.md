# Wrappli (`arikw/wrappli`)

[Wrappli](https://github.com/arikw/wrappli) is an open-source Android app (`Kotlin` + `Jetpack Compose`) that turns any website into a standalone Android APK directly on your phone — no computer, server, Google Play Services, or developer account required.

GPL-3.0-or-later licensed (with a commercial license available on request).

---

## Summary

Instead of creating browser home-screen shortcuts, Wrappli reads a site's HTML and Web App Manifest, patches a lightweight prebuilt `WebView` template APK (`template.apk`) on-device with a unique package name and Linux user ID, aligns it, signs it with an on-device EC P-256 key, and installs it via Android's `PackageInstaller`:

- **App-Level Isolation:** Each generated app has its own package name, isolated cookies/storage, independent sign-ins, multi-account copies, and separate network routing for per-app firewalls/VPNs (such as RethinkDNS or NetGuard).
- **WebView Shell Enhancements:** Supports icon/color customization, header/floating-menu/fullscreen layouts, forced dark mode, Mozilla Readability reader view, pinch-to-zoom & text scaling, find-in-page, auto-refresh, background audio playback with lock-screen controls, picture-in-picture, biometric/screen app lock, per-site permissions (camera, microphone, location), HTTPS enforcement with local-network exceptions, and Android TV (beta).
- **Privacy & Power Features:** Zero analytics or telemetry; optional RethinkDNS/EasyList ad & tracker blocking (`domains.bin` + `filters.txt`), Greasemonkey-style userscripts (Greasy Fork, URL, or file), and Web Push notifications routed through Wrappli's UnifiedPush/Mozilla autopush foreground service when enabled.
- **Portability & Backups:** Share an app and its settings via `#` links (`wrappli.wzmn.net/app/`), batch-update generated apps while keeping their storage, and back up/restore the signing key and app configs in a password-protected archive.

---

## Best For

- Wrapping self-hosted web dashboards (e.g., n8n, Home Assistant, local tools) or everyday websites into isolated Android apps without building a native or Capacitor project.
- Keeping multiple accounts on the same site cleanly separated or routing specific websites through different per-app VPN/firewall rules.
- De-Googled or privacy-focused Android setups (Android 10+) wanting ad blocking, userscripts, and optional Mozilla-backed Web Push without Play Services.

## Avoid When

- You are shipping a custom mobile product or Play Store app that needs native device plugins or bundled frontend assets (use `react-vite-capacitor.md`).
- Your target site requires HTTP Basic/Digest browser auth dialogs, receiving shared files from Android (only text/links are supported), or full PWA APIs such as background sync or app badging.
- You cannot comply with `GPL-3.0-or-later` and do not plan to arrange a commercial license.

---

## Setup

### Install on Android (10+)

Supports phones, tablets, and Android TV (beta):

- **Obtainium (recommended for updates):** Add `https://github.com/arikw/wrappli` in Obtainium (auto-update GitHub check starts disabled when installed via Obtainium or an app store).
- **Direct APK:** Download `wrappli.apk` from [GitHub Releases](https://github.com/arikw/wrappli/releases).
- **Verify Release Provenance:** Every release is built from its tagged commit by GitHub Actions (`verify-release.yml`) and signed with GitHub Artifact Attestations:

```bash
gh attestation verify wrappli.apk --repo arikw/wrappli
```

### Build from Source

Builds run inside the repo's container definition (`docker/builder.Containerfile` with JDK and Android CLI tools):

```bash
git clone https://github.com/arikw/wrappli.git
cd wrappli

# Build the builder image once (or after Containerfile changes)
podman build -t localhost/wrapp-builder - < docker/builder.Containerfile

# Build debug APK (manager/build/outputs/apk/debug/manager-debug.apk) and run JVM tests
scripts/gradle assembleDebug
scripts/gradle test
```

---

## Architecture (`docs/DEVELOPMENT.md`)

| Module | Role |
|---|---|
| `shell/` | Prebuilt single-activity full-screen `WebView` template APK (minimal AndroidX `SwipeRefreshLayout`, no Compose) |
| `manager/` | Jetpack Compose manager app embedding `template.apk` to create, edit, sign, install, and update wrapped apps |
| `apkengine/` | Pure-JVM library using `ARSCLib` + `apksig` (v2 + v3 signatures) to rewrite package names, icons, and `assets/wrapp.json` |
| `webmanifest/` | Pure-JVM HTML & Web App Manifest parser (with hidden-WebView fallback when sites block plain HTTP requests) |

---

## Project Integration

- **Files generated:** Installed per-site APKs on Android, password-protected backup files containing the EC P-256 signing key and app settings, and `manager/build/outputs/apk/` artifacts when building from source.
- **Files committed:** This tool note and index entries in `README.md`, `MANIFEST.json`, `AGENTS.md`, and `QUICK_START.md`.
- **Files ignored:** Generated `template.apk` copies, Gradle build outputs, debug keystores, and exported signing key backups.
- **Required docs updates:** `README.md`, `MANIFEST.json`, `AGENTS.md`, and `QUICK_START.md`.

---

## Lessons Learned

- **Back up the signing key right away:** Wrappli signs every wrapped app with one generated EC P-256 key encrypted via Android Keystore (`PKCS#12` / AES-256-GCM). If Wrappli is uninstalled or the phone is reset without a Wrappli backup (**Menu → Backup…**) or E2EE Seedvault backup, existing wrapped apps cannot be updated and must be recreated from scratch (losing site data).
- **WebView != full PWA:** Push notifications only work for sites that actively implement Web Push, and require enabling Wrappli's Mozilla autopush foreground connection (`PushSetupActivity`); Gmail mobile and desktop-only notification sites will not notify.
- **Self-update check behavior:** Direct APK installs check GitHub once daily for new versions (nothing identifying is sent; toggle under **⋮ → Check for updates**).

---

## Resources

- **GitHub Repository:** [arikw/wrappli](https://github.com/arikw/wrappli)
- **Releases:** [GitHub Releases](https://github.com/arikw/wrappli/releases)
- **Developer Docs:** [`docs/DEVELOPMENT.md`](https://github.com/arikw/wrappli/blob/master/docs/DEVELOPMENT.md) · [`docs/RELEASING.md`](https://github.com/arikw/wrappli/blob/master/docs/RELEASING.md) · [`LICENSING.md`](https://github.com/arikw/wrappli/blob/master/LICENSING.md)
- **License:** GPL-3.0-or-later

---

## Status

Status: active development (v0.1.11 latest release)
Stars: 340 on GitHub
License: GPL-3.0-or-later
