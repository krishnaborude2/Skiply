<div align="center">
  <img src="assets/skiply-icon.png" alt="SkipLye App Icon" width="110" />
  <h1>SkipLye</h1>
  <p><strong>Smart Ad-Skip & Reels Companion for Instagram on Android</strong></p>

  <p>
    <a href="https://github.com/krishnaborude2/Skiply/releases/latest">
      <img src="https://img.shields.io/badge/Download-v1.0.4%20APK-7C4DFF?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK" />
    </a>
  </p>
</div>

---

## Overview

**SkipLye** works alongside Instagram's built-in Reels Auto Scroll feature. When Instagram displays a confirmed advertisement disclosure (**Sponsored**, **Paid partnership**, **Ad**, or **Ads** grid), SkipLye performs a single skip gesture—leaving normal Reels untouched.

### Key Features
- **Production-Only Mandatory Update System (`v1.0.4`):** Ignores GitHub **Pre-releases** and **Drafts**. When a new **production** version is published, SkipLye posts an Android update notification and locks the app behind a non-dismissible **Update Now** prompt until updated.
- **Full Support for Reels Opened from Home:** Reliably counts Reels and skips Sponsored / Ad / CTA Reels opened directly from Instagram Home Feed (`Add comment…` inline bar + `clips_viewer_container`), Explore, or Profile.
- **Auto-Start on Permission Grant:** Granting Android Accessibility permission automatically enables SkipLye and starts monitoring—with a single **Stop SkipLye** control inside the app.
- **Live Floating Reels Counter:** Lightweight top-center **`Reels`** counter pill visible while browsing Instagram.
- **30-Day Analytics:** Local SQLite statistics tracking daily Reels watched, ads detected, ads skipped, and 7D/30D focus trends.
- **Privacy-First:** Never reads direct messages, passwords, account handles, checkout screens, or apps outside `com.instagram.android`. See [PRIVACY.md](PRIVACY.md) or the [Privacy Policy Page](https://krishnaborude2.github.io/Skiply/privacy.html).

---

## Download & Install (`v1.0.4`)

1. Download **`SkipLye-v1.0.4.apk`** from [**Latest Release**](https://github.com/krishnaborude2/Skiply/releases/latest).
2. **If you already installed `v1.0.1`–`v1.0.3`:** Opening the app will show an update popup—tap **Update Now** to download and upgrade in place.
3. **Fresh install options:**
   - **Recommended (`ADB` via PC):** Run `adb install -r SkipLye-v1.0.4.apk` (avoids Google Play Protect browser sideload warnings and Android 13+ Restricted Settings).
   - **Browser/Chrome Install:** On phones with Google Play Protect Enhanced Fraud Protection, browser installs of Accessibility apps require temporarily pausing Play Protect scanning in **Play Store → Play Protect → Settings**, installing the APK, re-enabling Play Protect, and allowing **Restricted Settings** under **Android Settings → Apps → SkipLye → ⋮**.
4. Enable **SkipLye Ad-Skip Companion** in **Android Settings → Accessibility** — monitoring starts automatically!

---

## Release Verification (`v1.0.4`)

- **Package ID:** `io.github.krishnaborude2.skiplye` (`versionCode 5`, `versionName 1.0.4`)
- **APK File:** `SkipLye-v1.0.4.apk` (`50.6 MB` / `53,106,724` bytes)
- **APK SHA-256:** `D742BF041B5A0590C1F9D70777C85CCB9996D54A079B9C17B74F4097AD2F9409`
- **Signing Certificate SHA-256:** `c3d47d0901d0ef7171bd0a0c1bb6cc4c3fa4a12b0217710091672c62732c415f`
- **Minimum Android Version:** Android 7.0 (API 24)
