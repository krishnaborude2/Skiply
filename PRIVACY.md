# SkipLye — Privacy Policy

## 1. Offline-First Architecture
SkipLye operates completely offline. The application does not integrate Firebase, third-party analytics SDKs, advertising SDKs, or any remote backend server. No data leaves your device.

## 2. Accessibility Data Processed in Memory
When enabled and Instagram (`com.instagram.android`) is in the foreground, SkipLye inspects visible accessibility labels in memory solely to check whether the active view displays **"Sponsored"**, **"Paid partnership"**, **"Ad"**, or **"Ads"** disclosures (and counts distinct Reels watched for the optional floating counter). Node trees are discarded immediately after evaluation and are never written to disk or transmitted.

## 3. Data Stored Locally on Your Device
SkipLye stores only user preferences (such as Auto Skip, optional Stories/Home Feed toggles, floating counter setting, language dictionary, and gesture duration) in Android `SharedPreferences`, and non-personal session counters and 30-day Reels/ad summaries in a local SQLite database for the Statistics screen.

## 4. Data We Never Access or Store
SkipLye does not read, record, or store Instagram direct messages, passwords, personal account credentials, private conversations, checkout pages, media files, or content from any application other than Instagram.

## 5. User Control
You can pause monitoring anytime by tapping **Disable SkipLye** in the app or turning off **SkipLye Ad-Skip Companion** in **Android Settings → Accessibility**. Uninstalling the app removes all locally stored preferences and statistics.
