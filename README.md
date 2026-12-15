<div align="center">
  <img src="assets/skiply-icon.png" alt="SkipLye App Icon" width="110" />
  <h1>SkipLye</h1>
  <p><strong>Instagram Reels Ad-Skipper & Live Counter for Android</strong></p>

  <p>
    <a href="https://github.com/krishnaborude2/Skiply/releases/latest">
      <img src="https://img.shields.io/badge/Download-Latest%20APK-7C4DFF?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK" />
    </a>
  </p>

  <p>
    Package ID: <code>io.github.krishnaborude2.skiplye</code> &middot; Android 7.0+ (API 24+) &middot; 100% Offline
  </p>
</div>

---

**SkipLye** is an offline-first Android companion app for Instagram Reels. When you watch Reels—whether manually or alongside Instagram's built-in Reels Auto Scroll—SkipLye watches only for visible **Sponsored** and **Paid partnership** ad disclosure labels and automatically performs **one smooth upward swipe** so you move straight to the next Reel.

Normal Reels are left completely untouched.

---

## Screenshots

<table>
  <tr>
    <td align="center"><b>Live Reels Counter on Instagram</b></td>
    <td align="center"><b>Home Dashboard</b></td>
    <td align="center"><b>30-Day Reels & Time Saved</b></td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/live-overlay.png" alt="Live top-center Reels counter pill over Instagram Reels" width="240" />
    </td>
    <td align="center">
      <img src="docs/screenshots/dashboard.png" alt="SkipLye Home Dashboard" width="240" />
    </td>
    <td align="center">
      <img src="docs/screenshots/statistics.png" alt="SkipLye Statistics and 1-Month Analysis" width="240" />
    </td>
  </tr>
  <tr>
    <td align="center"><b>Accessibility Disclosure</b></td>
    <td align="center"><b>Detection & Gesture Settings</b></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/screenshots/permissions.png" alt="SkipLye Accessibility Disclosure and Permission screen" width="240" />
    </td>
    <td align="center">
      <img src="docs/screenshots/settings.png" alt="SkipLye Detection and Gesture Settings" width="240" />
    </td>
    <td></td>
  </tr>
</table>

---

## Key Features

- **Automatic Ad Skipping:** Detects visible **Sponsored** and **Paid partnership** labels in Instagram Reels and performs a single upward swipe, leaving normal Reels alone.
- **Reels Tab & Home Reel Feed Support:** Works both in the dedicated Instagram Reels tab and when opening a Reel from the Home feed—without double-counting or triggering inside comments.
- **Optional Story Ad Skip:** Optionally skip sponsored Stories with a horizontal right-to-left swipe (off by default; configurable in **Settings**).
- **Live Top-Center Reels Counter:** Floating status pill anchored at the top-center of your screen (`Reels N`) while Instagram is open so you stay aware of how many Reels you've watched.
- **Daily & 1-Month (30-Day) Analytics:** Tracks Reels watched today, normal Reels vs. ads skipped, **You Saved** time estimate, and persistent 7-day / 30-day charts stored locally on your device.
- **Multi-Language Label Detection:** Built-in support for `en`, `es`, `fr`, `de`, `pt`, `hi`, or `all` languages simultaneously.
- **Reliable Long Sessions:** Includes screen-off/screen-on recovery, stale accessibility session checks, and an **Unrestricted Battery** setup prompt so SkipLye keeps working even after Instagram sits in the background for hours.
- **Portrait Lock & Foldable Support:** Locked to vertical portrait orientation and adapts cleanly across compact phones, foldable cover/unfolded screens, and dual-screen devices.
- **Auto-Start & In-App Updates:** Granting Accessibility permission automatically starts SkipLye, with a single **Stop SkipLye** button inside the app and automatic checks against GitHub Releases for production updates (pre-releases are ignored).
- **100% Offline & Private:** Zero accounts, zero analytics servers, and zero collection of Instagram messages, passwords, or private data. See [PRIVACY.md](PRIVACY.md) or the [Privacy Policy Page](https://krishnaborude2.github.io/Skiply/privacy.html).

---

## How It Works

1. **Open SkipLye** and review the Accessibility permission disclosure.
2. **Enable SkipLye** in **Android Accessibility Settings** — monitoring starts automatically as soon as permission is granted.
3. *(Recommended)* Set **Battery usage** to **Unrestricted** for SkipLye so Android does not pause the service during long sessions.
4. **Open Instagram** and watch Reels normally (or enable Instagram's native Reels Auto Scroll).
5. SkipLye monitors only the active Instagram window:
   - Shows the floating `Reels` counter pill at the top-center of your screen.
   - Ignores normal organic Reels completely.
   - Triggers **one swipe** when a verified **Sponsored** or **Paid partnership** disclosure is detected on the current item.

---

## Download & Setup Guide

### 1. Download & Install the APK

1. Open the **[Latest Release](https://github.com/krishnaborude2/Skiply/releases/latest)** page in Chrome on your Android phone and download `SkipLye-vX.X.X.apk` (or install via PC using `adb install -r SkipLye-vX.X.X.apk`).
2. When prompted, allow Chrome to **Install unknown apps**.
3. **If Google Play Protect blocks or warns about the browser install** (common for sideloaded apps that use Android AccessibilityService):
   - Tap **More details** → **Install anyway**, or temporarily pause Play Protect scanning in **Play Store → Play Protect → Settings**, install the APK, and turn Play Protect back on.
4. **Android 13+ Restricted Settings (if the Accessibility toggle is greyed out):**
   - Open **Android Settings → Apps → SkipLye → ⋮ (top-right menu) → Allow restricted settings**.
5. Open **SkipLye**, tap **Grant Accessibility Permission** → **Downloaded apps** → **SkipLye** → turn **Use SkipLye** **ON**.

### 2. Keep SkipLye Reliable in the Background

On Xiaomi, Samsung, Vivo, Oppo, Realme, and OnePlus phones, aggressive battery optimization can suspend accessibility services after a few hours:

- Open **Phone Settings → Apps → SkipLye → Battery** and select **Unrestricted** (or **No restrictions**).

---

## Privacy & Safety Commitments

SkipLye reads only the minimal UI labels inside `com.instagram.android` needed to detect whether the currently visible Reel or Story is marked **Sponsored** or **Paid partnership** and to track Reel counts locally.

- **Does NOT** read direct messages, passwords, emails, notifications, or unrelated apps.
- **Does NOT** like, comment, follow, or click on posts or advertisements.
- **Does NOT** upload data to any server; all counts and 30-day statistics stay locally on your device.
- **Fail-safe design:** If an ad label is not exposed cleanly by Instagram's accessibility nodes, SkipLye records a diagnostic locally and refuses to swipe blindly.

Full policy: [PRIVACY.md](PRIVACY.md) · [Privacy Policy Page](https://krishnaborude2.github.io/Skiply/privacy.html)
