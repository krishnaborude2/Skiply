<div align="center">
  <img src="assets/skiply-icon.png" alt="SkipLye App Icon" width="110" />
  <h1>SkipLye</h1>
  <p><strong>Smart Ad-Skip & Reels Companion for Instagram on Android</strong></p>

  <p>
    <a href="https://github.com/krishnaborude2/Skiply/releases/latest">
      <img src="https://img.shields.io/badge/Download-v1.0.1%20APK-7C4DFF?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK" />
    </a>
  </p>
</div>

---

## Overview

**SkipLye** works alongside Instagram's built-in Reels Auto Scroll feature. When Instagram displays a confirmed advertisement disclosure (**Sponsored**, **Paid partnership**, **Ad**, or **Ads** grid), SkipLye performs a single skip gesture—leaving normal Reels untouched.

### Key Features
- **Auto-Start on Permission Grant (`v1.0.1`):** Granting Android Accessibility permission automatically enables SkipLye and starts your session—with a single **Stop SkipLye** control inside the app.
- **In-App Update Alert (`v1.0.1`):** Automatically notifies installed users when a newer GitHub release is published.
- **Automatic Ad Skipping:** Detects visible **Sponsored**, **Paid partnership**, **Ad**, and **Ads** disclosures in Reels by default, plus optional toggles for **Stories** and **Home Feed**.
- **Live Floating Reels Counter:** Lightweight top-center **`Reels`** counter pill visible while browsing Instagram.
- **30-Day Analytics:** Local SQLite statistics tracking daily Reels watched, ads detected, ads skipped, and 7D/30D focus trends.
- **Privacy-First:** Never reads direct messages, passwords, account handles, checkout screens, or apps outside `com.instagram.android`. See [PRIVACY.md](PRIVACY.md).

---

## Download & Install (`v1.0.1`)

1. Download **`SkipLye-v1.0.1.apk`** from [**Latest Release**](https://github.com/krishnaborude2/Skiply/releases/latest).
2. **Install options:**
   - **Recommended (`ADB` via PC):** Run `adb install -r SkipLye-v1.0.1.apk` (avoids Google Play Protect browser sideload warnings and Android 13+ Restricted Settings).
   - **Browser/Chrome Install:** On phones with Google Play Protect Enhanced Fraud Protection, browser installs of Accessibility apps require temporarily pausing Play Protect scanning in **Play Store → Play Protect → Settings**, installing the APK, re-enabling Play Protect, and allowing **Restricted Settings** under **Android Settings → Apps → SkipLye → ⋮**.
3. Enable **SkipLye Ad-Skip Companion** in **Android Settings → Accessibility** — monitoring starts automatically!

---

## Release Verification (`v1.0.1`)

- **Package ID:** `io.github.krishnaborude2.skiplye` (`versionCode 2`, `versionName 1.0.1`)
- **APK File:** `SkipLye-v1.0.1.apk` (`50.6 MB` / `53,106,696` bytes)
- **APK SHA-256:** `E186A2A5FE1791ABF90E36C29319C7C9C4F18D8BAC5613D155EA57AD413D74FB`
- **Signing Certificate SHA-256:** `c3d47d0901d0ef7171bd0a0c1bb6cc4c3fa4a12b0217710091672c62732c415f`
- **Minimum Android Version:** Android 7.0 (API 24)
