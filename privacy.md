---
layout: default
title: Privacy Policy — Fraud Call Center Tycoon
permalink: /privacy/
---

# Privacy Policy — Fraud Call Center Tycoon

**Effective date:** 2026-12-24
**Publisher:** FCCT Studio
**Contact:** [fcct.support@gmail.com](mailto:fcct.support@gmail.com)
**App package:** `com.fcctstudio.callcentertycoon`

## 1. What this app is

Fraud Call Center Tycoon ("FCCT," "the game," "we") is a satirical idle-tycoon mobile game about a fictional call-center operation. All characters, schemes, victims, brand names, phone numbers, and events depicted are entirely fictional; any resemblance to real people, companies, or agencies is coincidental and used for parody. The game does not teach real fraud techniques and does not endorse or promote illegal activity.

The game is intended for a mature audience: **you must be at least 13 years old (16 in the EEA/UK, per GDPR Article 8)** to use the app.

**Important Safety Disclaimer:** The game is a local simulation. It does not dial real phone numbers, send actual SMS/text messages, connect to cellular telephone networks, or interact with your device's actual phone dialer, contacts, or call logs in any way. All "calls" and "schemes" are fully virtual, simulated in-game text and animations.

## 2. Information we collect

We collect only the minimum needed to run the game, keep it working, and improve it.

*Note on accounts:* If you launch the game without signing in with email or Google, we automatically sign you in with **Firebase anonymous authentication** — a randomly generated user ID with no personal identifiers (no email, no name). Anonymous sign-in enables cloud save and analytics but does not link to any external identity. You can upgrade an anonymous account to email or Google later without losing progress.

| Category | Examples | Purpose | Retention |
|---|---|---|---|
| **Account** | Firebase Auth user ID (uid — anonymous by default, or linked to your email or Google account if you choose to sign in), email if you use Email sign-in, Google account ID if you use Google Sign-In | Log you in, sync your save across devices | Until you delete your account or 24 months of inactivity |
| **Save data** | Your in-game progress: cash balances, workers, upgrades, schemes, timestamps | Cloud-save so you don't lose progress if you switch devices | Same as account |
| **Gameplay telemetry** | Session start and end with totals for the session (taps, in-game sales, payouts, purchases), play time, startup and tutorial steps, game stage reached, rare in-game events (raids, prison, laundering unlocks, prestige, shop and boost use, scam-lure outcomes), whether a rewarded ad was offered, unavailable or failed to load, suspected cheating, short error messages. Each record carries a random session ID, your Firebase uid, app version, platform, language and sign-in type | Understand which features work, tune game balance, debug problems, and prevent abuse | Up to 14 months, then deleted or aggregated where feasible |
| **Advertising data** | Android Advertising ID and similar device identifiers, consent status, ad interactions, and app and ad performance diagnostics — collected by the Google Mobile Ads SDK, only after the consent step (see §4) | Showing and measuring optional rewarded video ads, personalization where allowed, analytics, fraud prevention | Held by Google under its own policies |
| **Approximate location** | Country, region or general area estimated from your IP address (never GPS) by Google services, including AdMob | Deciding whether consent is required, delivering and measuring ads, fraud prevention | Held by Google under its own policies; we do not store it |
| **Device/app info** | Platform, app version, language in our telemetry; Google AdMob also receives technical details about your device, such as its model and Android version | Debugging, compatibility, ad delivery, fraud prevention | Up to 14 months for our telemetry; held by Google under its own policies for AdMob |

**We do NOT collect or access:** your device's precise GPS location, real phone contacts, real call logs, SMS/text messages, photos, microphone input, or web browsing history. We do not read the Android Advertising ID ourselves — the Google Mobile Ads SDK does, and only after the consent step described in §4.

**Notifications:** if you allow them, reminders are scheduled by the game on your device. We do not use a push-messaging service and do not send your data anywhere to deliver them.

## 3. Legal bases (GDPR, if you're in the EEA/UK)

- **Contract** — providing you the game service (save, account)
- **Consent** — ads, where consent is legally required. You can decline in the consent form and change your choice later in Settings → Ads & privacy → Manage ad consent.
- **Legitimate interest** — security, fraud prevention, product analytics, game balancing, and debugging
- **Legal obligation** — tax records for in-app purchases (when we roll out IAP)

## 4. Advertising

FCCT shows **optional rewarded video ads** — short videos you choose to watch in exchange for in-game bonuses. We do NOT show forced interstitials or banners. Our ad partner is **Google AdMob**, through the Google Mobile Ads SDK.

**When ad data is processed:**

- **Consent comes first.** When the game starts, Google's User Messaging Platform (UMP) checks whether consent is required in your region and, if it is, shows you a consent form. The ad SDK starts only after you have answered the form, or after UMP reports that consent is not required where you are. Until then no ad is requested.
- **Ads may be loaded in advance.** After that step, the game may request an ad from AdMob while a "Watch ad" button is on screen, so that the video starts without a delay. This means AdMob can receive the data listed below even if you never tap the button. The video itself plays only if you choose to watch it.

**What AdMob collects:** your IP address (used to estimate your approximate location), device identifiers such as the Android Advertising ID, how you interact with the app and with ads, and diagnostic information about how the app and the SDK perform. Google uses it to deliver and measure ads, for analytics, and to prevent fraud, and may personalize ads with it where that is allowed.

**Your choices:**

- **In the consent form** (where it is shown) — you can accept or decline personalized ads. If you decline, you may see non-personalized or limited ads, or no ads at all.
- **In the game, in any region** — open **Settings → Ads & privacy → Manage ad consent** and turn off **Personalized ads**. From then on we ask AdMob for non-personalized ads only. Where the consent form applies, the same button also reopens it so you can change your answer.
- **On your device** — you can reset or delete your Advertising ID in Android's ads settings.

Non-personalized ads still use some data, such as your approximate location and device information, to show and measure ads and to prevent fraud.

Everything in the game except the ad bonuses works the same whatever you choose.

How Google uses data in ads: [policies.google.com/technologies/ads](https://policies.google.com/technologies/ads)

## 5. In-app purchases

When we enable IAP (currently disabled), purchases are processed by **Google Play Billing**. We don't see or store your credit card. Google Play stores the transaction record and shares only the purchase status and product ID with us.

Refunds are handled through Google Play according to Google Play's policies.

## 6. Third parties we share data with

| Party | What we share | Why |
|---|---|---|
| Google Firebase (Authentication, Cloud Firestore) | Account, cloud save, custom gameplay telemetry, auth tokens | Login, backend services, cloud save, diagnostics |
| Google Sign-In / Android Credential Manager | Google ID token, email/display name if provided by Google | Optional Google sign-in |
| Google AdMob (including the User Messaging Platform) | IP address and the approximate location estimated from it, Advertising ID and similar device identifiers, device information, app and ad interactions, diagnostics, consent status | Optional rewarded ads, consent, ad measurement and analytics, fraud prevention |
| Google Play (Play Integrity through Firebase App Check, in-app reviews) | Technical signals that the app and device are genuine; a rating or review, if you choose to leave one | Protecting our backend from abuse; letting you rate the game |
| Google Play Billing | Purchase status, product ID, purchase token/transaction reference | IAP transactions, when enabled |

All of these are Google services, and Google handles the data under its own privacy policy, linked below.

We do NOT sell your data for money. We do NOT share it with data brokers. Personalized advertising can count as "sharing" under some US state laws — see §7 for how to opt out.

Google Privacy Policy: [policies.google.com/privacy](https://policies.google.com/privacy)

Firebase privacy and security information: [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy)

## 7. Your rights

### Everyone
- **Access** — email [fcct.support@gmail.com](mailto:fcct.support@gmail.com) and we'll send you a copy of your data
- **Delete** — Settings → Account → Delete my account (in-app), OR email us. Full instructions and email-based path: [Account & Data Deletion](../data-deletion/). We act within 7 days and complete within 30 days.
- **Correct** — email us and tell us what needs correcting.

### EEA / UK residents
Additional rights under GDPR:
- Restrict processing
- Object to legitimate-interest processing
- Data portability (JSON export via email)
- Withdraw consent for personalized ads any time
- Lodge a complaint with your local data protection authority

### California residents
Additional rights under CCPA/CPRA:
- Right to know what personal information we collect
- Right to delete
- Right to correct
- Right to opt out of "sale" or "sharing" (we don't sell, but AdMob personalization can qualify as "sharing" for cross-context behavioral advertising — to opt out, open Settings → Ads & privacy → Manage ad consent and turn off Personalized ads)
- Right to non-discrimination for exercising your rights

Send requests to: [fcct.support@gmail.com](mailto:fcct.support@gmail.com). We verify identity by requiring the request come from the email address linked to your account. If you play without signing in, we hold no email for you, so the in-app option is the reliable way to delete your data.

### Children (under 13)
FCCT is not for children under 13. We do not knowingly collect data from users under 13. If you believe your child has provided us data, contact us and we will delete it.

## 8. Security

- Firebase and Firestore data are transmitted over HTTPS and encrypted at rest by Google
- Saves are HMAC-SHA256 signed (tamper-evident)
- Cloud saves are uploaded on a throttled schedule and skipped when the payload is unchanged (SHA-256 content hash), which minimises the amount of data leaving your device
- New installs are automatically signed in with **Firebase anonymous authentication** — a random uid with no personal identifiers (no email, no name required)
- The app includes Firebase App Check with Google Play Integrity, which helps tell the genuine app apart from modified copies and scripts
- Passwords (if you use Email sign-in) are handled by Firebase Auth and stored only in hashed form — we never store or see the plaintext

## 9. International data transfers

Firebase, Google Play, and AdMob may process data in countries other than where you live. Where required, Google and/or FCCT rely on appropriate transfer mechanisms such as standard contractual clauses or other legally recognized safeguards.

## 10. Changes to this policy

We'll post updates here with a new "Effective date." We will announce material changes in the app or in the release notes on Google Play.

## 11. Contact

**Email:** [fcct.support@gmail.com](mailto:fcct.support@gmail.com)
**Publisher:** FCCT Studio

---

## Change log

- **2026-12-24** — §4 rewritten: the app serves real AdMob ads (the note about Google's test ad unit is gone), ads may be loaded in advance after the consent step, and the ways to turn off personalized ads are listed, including for California. §2 and §6 now name everything AdMob collects (approximate location from IP address, app interactions, diagnostics, device identifiers) and give a fuller list of our own telemetry. Added local notifications, Play Integrity and in-app reviews. Corrected how passwords are stored, how to correct your data and how we announce changes.
- **2026-08-03** — **ads are now integrated and the Google Mobile Ads SDK is initialized in the app**; §2 and §4 rewritten accordingly (previous text said no ad SDK was loaded and no AAID was read, which stopped being true when ads were switched on). Clarified that no ad request happens before the UMP consent step, and that ads currently serve from Google's public test unit while store review and AdMob verification complete.
- **2026-07-12** — clarified age gate (13, or 16 in EEA/UK per GDPR Art. 8); reflected anonymous-auth default for fresh installs (no more purely-local "Guest" mode); telemetry rewrite from sampled per-event to session-end aggregate counters; explicitly stated that ads are not integrated in the current release and AAID is not collected; added cloud-save hash-skip note in §8.
- **2026-07-09** — initial publication.
