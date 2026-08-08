---
title: Merge Legion Privacy Policy
layout: default
permalink: /privacy-en/
---

# Merge Legion Privacy Policy

**Effective date**: July 11, 2026
**Last updated**: August 8, 2026

> **Summary of the August 8, 2026 revision** — the advertising SDK changed from AppLovin MAX to **Google AdMob**, and **Firebase Analytics**, **Firebase Remote Config** (usage analytics and remote configuration), and **Unity IAP** (in-app purchase processing) were added. Sections 4 and 5 have been revised accordingly.

This Privacy Policy describes how Merge Legion (the "App") handles your information.

*[한국어 버전 / Korean version](/privacy/)*

---

## 1. Data Controller

| | |
|---|---|
| App name | Merge Legion |
| Package name | `com.indieh2j.mergelegion` |
| Operator | indieh2j (individual developer) |
| Contact | indieh2j@gmail.com |

---

## 2. Summary

- The App has **no account system** (no sign-up or login), and the operator does **not directly collect** personally identifiable information such as your name or phone number.
- All game data (stage progress, permanent upgrades, settings, remove-ads purchase flag, etc.) is stored **only on your device** and is never sent to the operator's servers. The operator does not run any server.
- However, the third-party SDKs below automatically collect certain data for **advertising, in-app purchases, and usage analytics**, and data collected by the **advertising SDK is shared with third parties** (Section 4).

---

## 3. Data Collected by the App Itself

The App collects and transmits **no personal data** to the operator.

| Data | Storage | Transmitted externally |
|---|---|---|
| Game progress (wave progress, gold, permanent upgrades, etc.) | Local device storage | No |
| Game settings (sound, etc.) | Local device storage | No |
| Remove-ads / subscription purchase flags | Local device storage | No |

---

## 4. Data Collected by Third-Party SDKs

The App uses the following third-party services for advertising, in-app purchases, and usage analytics. Each service collects and processes data under its own privacy policy. All data below is **encrypted in transit using TLS**.

### 4.1. Google AdMob (Advertising)

| | |
|---|---|
| Data collected | Advertising ID (Android ad ID), app set ID and other device identifiers, IP address (used to estimate approximate location), device information (model, OS version), ad interaction data (impressions, clicks), app and SDK performance and diagnostic information |
| Purpose | Ad serving, ad performance measurement and analytics, fraud prevention |
| **Shared with third parties** | **Yes** — Google automatically collects the above and shares it with third parties (advertisers and advertising partners) for **advertising, analytics, and fraud prevention** purposes |
| Processor | Google LLC |
| Privacy policy | <https://policies.google.com/privacy> · <https://policies.google.com/technologies/ads> |

### 4.2. Firebase Analytics (Usage Analytics)

| | |
|---|---|
| Data collected | App instance ID, advertising ID, IP address (masked, used to estimate approximate location), in-app purchase and subscription transactions, app usage events (game start/end, card picks, upgrade purchases, ad views, tutorial progress, etc.), device and app information (model, OS version, app version, language, country) |
| User properties | Subscription status, remove-ads purchase status, highest stage band reached — these are **non-identifying categorical values** |
| Purpose | Usage analytics, balance and content improvement, identifying errors and drop-off points |
| Shared with third parties | No — Google processes this data as a service provider on the operator's behalf |
| Processor | Google LLC |
| Privacy policy | <https://policies.google.com/privacy> · <https://firebase.google.com/support/privacy> |

### 4.3. Firebase Remote Config (Remote Configuration)

| | |
|---|---|
| Data collected | Country, language, time zone, platform and OS version, app ID and app version |
| Purpose | Adjusting game configuration values (balance, feature availability) without requiring an app reinstall |
| Processor | Google LLC |
| Note | Required for the service to function; it cannot be turned off individually within the App |
| Privacy policy | <https://firebase.google.com/support/privacy> |

### 4.4. Unity IAP · Google Play Billing (In-App Purchases)

| | |
|---|---|
| Products | Remove ads (`remove_ads`), developer support tips (small/medium/large), Premium Membership (auto-renewing monthly subscription) |
| Data collected | Purchase history, purchase identifiers, **email address** (processed only ephemerally during payment processing and not stored), IP address (used to estimate approximate location), error and diagnostic information |
| Purpose | Payment processing, purchase restoration, subscription status verification, fraud prevention |
| Processor | Unity Technologies · Google LLC — **the operator has no access to your payment method details such as card numbers** |
| Privacy policy | <https://unity.com/legal/game-player-and-app-user-privacy-policy> · <https://policies.google.com/privacy> |

### 4.5. Unity Diagnostics (Crash Reporting)

| | |
|---|---|
| Data collected | Crash logs, error stack traces, device and OS information |
| Purpose | Diagnosing and fixing app errors |
| Processor | Unity Technologies |
| Privacy policy | <https://unity.com/legal/game-player-and-app-user-privacy-policy> |

### 4.6. Google UMP (Ad Consent Management)

| | |
|---|---|
| Data collected | Consent status for ad personalization and related purposes |
| Purpose | Obtaining and storing consent from users in regulated regions (EEA, UK, etc.) |
| Processor | Google LLC |
| Privacy policy | <https://policies.google.com/privacy> |

---

## 5. Ad Personalization and Consent (GDPR)

- Users in the European Economic Area (EEA), the UK, and other regulated regions are shown a **consent message (Google UMP) before any ads are displayed**, and may accept or decline personalized advertising.
- **A single consent applies to both advertising and analytics.** The result is passed to Google's Consent Mode v2 as four signals (`analytics_storage`, `ad_storage`, `ad_user_data`, `ad_personalization`). All four signals **start as "denied" when the App is installed** and only change to "granted" after you give consent.
- **The `ad_personalization` signal is always kept "denied" in this App** — the App does not use data collected via Firebase Analytics for personalized advertising.
- ⚠️ **Declining consent does not entirely stop analytics transmission.** If you decline, Google may still receive events for aggregation and modeling purposes **without any information identifying your device or you** (this is how Google Consent Mode works). Such data is not used to identify individuals.
- Declining consent does not prevent you from playing the game (non-personalized ads may be shown, or ads may be limited).
- No ads are shown if you have purchased the remove-ads product or have an active Premium Membership.

---

## 6. Data Retention and Deletion

- **Local game data**: deleted immediately when you uninstall the App or clear its data in your device settings. The operator keeps no copy.
- **Advertising ID**: can be **reset or deleted** at any time in your device settings (**Settings → Google → Ads**). Deleting the advertising ID stops personalized advertising and advertising-ID-based collection.
- **Data collected by third-party SDKs**: retained under each processor's privacy policy. You may request deletion directly from the processor or through the operator contact below.

---

## 7. Children's Privacy

The App is not directed at children under 13 and does not knowingly collect personal information from children.

---

## 8. Your Rights

You may request access to, correction of, deletion of, or restriction of processing of your personal data. Contact <indieh2j@gmail.com> and we will respond promptly.

---

## 9. Changes to This Policy

Any changes to this policy will be posted on this page with the revised effective date. Material changes will additionally be announced via app update notes.

---

## 10. Contact

- Email: <indieh2j@gmail.com>
