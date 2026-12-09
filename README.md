<div align="center">
  <img src="assets/skiply-icon.png" alt="SkipLye App Icon" width="110" />
  <h1>SkipLye</h1>
  <p><strong>Smart Ad-Skip & Reels Companion for Instagram on Android</strong></p>

  <p>
    <a href="https://github.com/krishnaborude2/Skiply/releases/latest">
      <img src="https://img.shields.io/badge/Download-v1.0.2%20APK-7C4DFF?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK" />
    </a>
  </p>
</div>

---

## Overview

**SkipLye** works alongside Instagram's built-in Reels Auto Scroll feature. When Instagram displays a confirmed advertisement disclosure (**Sponsored**, **Paid partnership**, **Ad**, or **Ads** grid), SkipLye performs a single skip gesture—leaving normal Reels untouched.

### Key Features
- **Works on Reels Opened Anywhere (`v1.0.2`):** Automatically counts Reels and skips Sponsored / Paid Partnership / CTA (`Learn more`, `Shop now`) ads even when you tap a Reel directly from the **Home Feed**, Explore, or Profile without switching to the Reels tab.
- **Auto-Start on Permission Grant:** Granting Android Accessibility permission automatically enables SkipLye and starts monitoring—with a single **Stop SkipLye** control inside the app.
- **In-App Update Alert:** Automatically notifies installed users (`v1.0.1+`) with an update popup whenever a newer GitHub release is published.
- **Automatic Ad Skipping:** Detects visible **Sponsored**, **Paid partnership**, **Ad**, and **Ads** disclosures in Reels by default, plus optional toggles for **Stories** and **Home Feed**.
- **Live Floating Reels Counter:** Lightweight top-center **`Reels`** counter pill visible while browsing Instagram.
- **30-Day Analytics:** Local SQLite statistics tracking daily Reels watched, ads detected, ads skipped, and 7D/30D focus trends.
- **Privacy-First:** Never reads direct messages, passwords, account handles, checkout screens, or apps outside `com.instagram.android`. See [PRIVACY.md](PRIVACY.md).

---

## Download & Install (`v1.0.2`)

1. Download **`SkipLye-v1.0.2.apk`** from [**Latest Release**](https://github.com/krishnaborude2/Skiply/releases/latest).
2. **If you already installed `v1.0.1`:** Opening the app will show an **Update Available (v1.0.2)** popup—tap **Update Now** to download and upgrade in place.
3. **Fresh install options:**
   - **Recommended (`ADB` via PC):** Run `adb install -r SkipLye-v1.0.2.apk` (avoids Google Play Protect browser sideload warnings and Android 13+ Restricted Settings).
   - **Browser/Chrome Install:** On phones with Google Play Protect Enhanced Fraud Protection, browser installs of Accessibility apps require temporarily pausing Play Protect scanning in **Play Store → Play Protect → Settings**, installing the APK, re-enabling Play Protect, and allowing **Restricted Settings** under **Android Settings → Apps → SkipLye → ⋮**.
4. Enable **SkipLye Ad-Skip Companion** in **Android Settings → Accessibility** — monitoring starts automatically!

---

## Release Verification (`v1.0.2`)

- **Package ID:** `io.github.krishnaborude2.skiplye` (`versionCode 3`, `versionName 1.0.2`)
- **APK File:** `SkipLye-v1.0.2.apk` (`50.6 MB` / `53,106,704` bytes)
- **APK SHA-256:** `D01FE6603A583AE95C757843BD004C5CEB66E4CAFA4D1CD1E1D858717CA412E4`
- **Signing Certificate SHA-256:** `c3d47d0901d0ef7171bd0a0c1bb6cc4c3fa4a12b0217710091672c62732c415f`
- **Minimum Android Version:** Android 7.0 (API 24)
