# Privacy Policy for Minimalista

**Last Updated**: December 26, 2026

## 1. Introduction
Thank you for using **Minimalista**! This Privacy Policy explains how information is handled when you use our Android launcher application. **Minimalista** is designed with privacy first: your launcher preferences, favorites, hidden apps list, to-do tasks, and screen time views are stored and processed locally on your device.

## 2. Data Collection & Purchases
- **Local App Data**: Minimalista does not upload your installed app list, notification content, to-do items, custom wallpapers, or usage statistics to developer-operated servers.
- **Google Play Billing & Subscriptions**: Optional **Minimalista PRO** subscriptions (monthly, annual) and lifetime purchases are processed exclusively by Google Play Billing (`com.android.vending.BILLING`). We never receive or store your payment card or banking details. Google Play handles purchase verification, subscription status, renewals, refunds, and cancellations under Google's Privacy Policy.
- **Diagnostics & Analytics**: Minimalista does not display ads or sell personal data. When Firebase Analytics/Crashlytics is configured in release builds, aggregated, anonymized usage events (such as onboarding completion or paywall interaction counters) and crash reports may be processed solely to improve stability and product quality.

## 3. Permissions & Services Used
To function as a minimalist Android launcher, **Minimalista** may request or use the following permissions and services:
- **Query All Packages (`QUERY_ALL_PACKAGES`)**: Core launcher permission used strictly on-device to discover, display, search, launch, rename, and hide installed apps.
- **Usage Access (`PACKAGE_USAGE_STATS`)**: Optional permission used locally to display daily/weekly screen time charts, unlock counts, top distracting apps, and Focus Mode pause screens.
- **Notification Listener (`BIND_NOTIFICATION_LISTENER_SERVICE`)**: Optional service used solely to count unread notifications per app and display numeric notification badges inside Minimalista. Notification text and personal message contents are never stored or transmitted.
- **Set Wallpaper (`SET_WALLPAPER`)**: Used to sync your device wallpaper with your chosen Minimalista theme color, gradient, or custom photo wallpaper selected via the Android system photo picker.
- **Camera (`CAMERA`)**: Optional shortcut permission to launch your device's camera app directly from the home screen.
- **Network State (`ACCESS_NETWORK_STATE`)**: Used solely to show a non-privileged Wi-Fi or Mobile connectivity label in the home screen status bar.
- **Post Notifications (`POST_NOTIFICATIONS`), Expand Status Bar (`EXPAND_STATUS_BAR`), and Set Alarm (`SET_ALARM`)**: Standard launcher utility permissions.
- **Google Play Billing (`com.android.vending.BILLING`)**: Used to process and restore Minimalista PRO purchases and subscriptions.

Minimalista does **not** request or use `READ_PHONE_STATE`, `SYSTEM_ALERT_WINDOW`, or `WRITE_EXTERNAL_STORAGE`.

## 4. Security & Data Retention
Your app settings, hidden apps password, to-do list, and custom wallpaper remain stored locally in your device's private app storage. Sensitive local billing test flags and analytics counters are excluded from Android cloud backup and device transfer rules.

## 5. Children's Privacy
Minimalista is intended for users aged **13 and older** and does not knowingly collect personal information from children under 13.

## 6. Changes to This Policy
We may update this Privacy Policy from time to time. Any changes will be posted on this page with an updated "Last Updated" date.

## 7. Contact Us
If you have any questions about this Privacy Policy, please contact us at **danielescripter@gmail.com**.
