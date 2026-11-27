---
app: to3
page: privacy
title: Privacy Policy
description: How Tō3 collects, uses, and protects information when you use live voice rooms and events.
navLabel: Privacy
order: 2
---

# Privacy Policy for Tō3

_Last updated: 26 November 2026_

Tō3 (“**we**,” “**our**,” or “**us**”) is published by **Rabbit Hole Apps**. This Privacy Policy explains how we collect, use, share, and protect information when you use the **Tō3** mobile application and related websites (for example, plan selection and billing pages).

By using Tō3, you agree to this policy. If you do not agree, do not use the App.

---

## 1. Who we are

**Data controller:** Justin Xavier Hale, doing business as Rabbit Hole Apps

**Privacy contact:** [rabbitholeapps26@gmail.com](mailto:rabbitholeapps26@gmail.com)  
**Legal hub:** [rabbitholeapps.com/legal](/legal/)

---

## 2. What Tō3 does

Tō3 provides **live, full-duplex voice communication** for events and crews. Hosts create events, share join codes, and participants may use the **microphone** when joining or hosting a live room. Events may be **public by default** unless you choose a private event.

---

## 3. Information we collect

Depending on how you use Tō3, we may process:

### 3.1 Account and profile

- **User ID** (Firebase Authentication user ID), linked to your account so we can authorize rooms, entitlements, moderation, and App Store / Stripe purchase binding.
- **Sign-in provider data** when you use **Google** or **Apple** (for example, email address, display name, and profile photo if the provider shares them).
- **Profile fields you add** (for example, display name, optional profile photo).
- **Phone number** if you choose to verify a phone number on your profile (used for host discovery when you opt in).
- **Terms acceptance** (`acceptedTermsVersion` and the time you accepted) when you agree to the current Terms of Use and EULA.
- **Reports and blocks** you submit, including the reason, optional note, related event, and the account you block. Reports are visible to Tō3 moderators. Your block list is visible to you.

### 3.2 Event and session data

- **Event information** you create or join (for example, titles, schedules, venue or location text, roles, invites, lobby state).
- **Session participation metadata** needed to operate rooms (for example, connection state, mute state, host/listener role).

### 3.3 Real-time audio and optional recordings

When you participate in a live session, **your voice audio (user content)** is processed in real time through our real-time communications infrastructure (**LiveKit** and related services) to deliver the session. That audio is for live communication; it is not stored as a full-room recording unless a host opts into the recording control below.

An eligible primary host may opt to record **only their own microphone** when taking a session live. The control is off until they turn on **Record my microphone**. Tō3 shows **Starting recording…** to that host while capture starts and **Recording primary host audio** to everyone in the room while a new recording is active. Older sessions that were already recording more than one microphone may still show **This event is being recorded** until they end. The file is one MP3 in our Google Cloud / Firebase Storage infrastructure. Event hosts and co-hosts may download it through a short-lived link; listeners do not receive recording access through the App.

If you do not want your audio included, do not turn recording on, or leave the room if you are the host who opted in. Other people in the room are not added to a new recording. Hosts are responsible for using recording in accordance with applicable law and any event or organization rules.

**How recordings are used.** A recording exists so the event's hosts can download that session. We do not send identifiable recordings to third-party AI training, and we do not use them to train AI models. We do not sell recordings. If a future feature would use an identifiable recording for research or AI, it will require a separate explicit opt-in and a way to withdraw that choice before it is turned on. That opt-in is not part of this release.

### 3.4 Device permissions and on-device data

With your permission, the App may access:

- **Microphone**: required for hosts and participants who publish audio in a live room.
- **Contacts**: only when you use **Pick from contacts** to invite hosts. The App opens the system contact picker; we receive only the phone number or email you select for lookup—not your full address book in the background. iOS does not require a separate contacts permission for that one-shot picker.
- **Notifications**: the system permission prompt appears when you tap **Notify me when live**, so we can alert you when that session starts.

The App does **not** access the camera or photo library. TO3 does not currently let you select or upload images for events. Profile images from Google or Apple Sign-In may still appear when the provider shares them.

The App may store **limited preferences** on your device (for example, sign-in state or UI choices).

### 3.5 Diagnostics and analytics

- **Crash and stability data** (Firebase Crashlytics), used to diagnose failures and improve reliability. Crash reports from signed-in sessions may include your Firebase User ID, which links the report to your TO3 account.
- **Product analytics** (Firebase Analytics / Google Analytics for Firebase) to understand aggregate usage and improve the App. These SDKs may process **device-level identifiers** needed for crash attribution and analytics.
- **Push notification tokens** (Firebase Cloud Messaging) when you enable notifications.

### 3.6 Payments

On iOS, subscriptions may be purchased through **Apple In-App Purchase**. iOS also offers Tō3 web checkout when the App Store account's storefront is the United States. Android uses web checkout and does not use Google Play Billing. Web subscriptions and day passes are processed through **Stripe**. Apple or Stripe collects and processes the payment details; Tō3 receives and retains **purchase / subscription history** needed to run the App—transaction identifiers, product, subscription status, renewal/expiration information, and limited account-linking data (including binding to your User ID)—to verify and grant paid features. Tō3 does not receive full card details from Apple or Stripe. If the in-app sponsor strip for **Legacy Ecowear** is enabled, it is a static link that opens that site in the browser. Tō3 does not add a tracking pixel or extra analytics call for that tap.

### 3.7 Location

We **do not collect precise GPS location** from your device for tracking. You may type a venue or address when creating an event. If you use **location search**, your search text may be sent to **Google Places** to suggest addresses.

---

## 4. How we use information

We use information to:

- Provide, secure, and improve Tō3.
- Authenticate users and authorize access to events and rooms.
- Operate live audio sessions, optional primary-host recordings and host downloads, and related notifications.
- Review reports of objectionable content or abusive users, hide blocked people from the reporting user's own lists and inbound audio, and suspend accounts or remove events that violate the Terms.
- Process and verify subscriptions and entitlements (via Apple, Stripe, and our servers).
- Diagnose crashes and understand aggregate usage.
- Comply with law and enforce our [EULA](/apps/to3/eula/) when necessary.

---

## 5. How we share information

We use service providers that process data on our behalf, including:

| Provider | Purpose |
|----------|---------|
| **Google Firebase / Google Cloud** | Authentication, database, storage, messaging, analytics, crash reporting, remote configuration, and recording-file storage |
| **LiveKit** | Real-time audio session and recording infrastructure |
| **Stripe** | Web checkout, subscriptions, and billing portal |
| **Apple** | iOS In-App Purchase, subscription status, and Sign in with Apple token revocation when that account is deleted |
| **Google Places** | Optional address suggestions when creating events |
| **Google / Apple** | Sign-in |

We **do not sell** your personal information as “sale” is commonly understood under **CCPA/CPRA**. We **do not show third-party advertising** in Tō3.

We may disclose information if required by law or to protect rights, safety, and security.

---

## 6. Legal bases (EEA / UK)

Where the **GDPR** applies, we rely on:

- **Contract**: providing the service you requested.
- **Legitimate interests**: security, fraud prevention, debugging, aggregate analytics, and reviewing reports of abuse.
- **Consent**: where required (for example, optional notifications, contacts access, or recording consent required by local law).

You may withdraw consent where applicable without affecting the lawfulness of processing before withdrawal.

---

## 7. Your rights (including California)

Depending on your region, you may have the right to **access**, **correct**, **delete**, **export**, or **object** to certain processing, and the right to **non-discrimination** for exercising privacy rights.

**California residents (CCPA/CPRA):** We do not sell personal information. You may request access to or deletion of personal information we hold. Contact us at the email below.

To **delete your account**, use **Profile → Delete account** in the App or email us. Deleting your account cancels active **Stripe** web subscriptions and forfeits remaining Tō3 paid access as described in our billing terms. It does **not** cancel an **Apple App Store** subscription; cancel that subscription through Apple before deletion if you do not want it to renew.

We will verify requests and respond within the time required by applicable law.

---

## 8. Retention

We retain information as long as needed to provide Tō3 and for legitimate business needs (for example, security, backups, and legal compliance). Tō3 does not currently apply a general automatic retention deadline to all optional event recordings. Event hosts may request removal of a recording by emailing us.

When you delete your account, we cancel active **Stripe** web subscriptions, remove Tō3's App Store transaction mapping without cancelling Apple billing, delete your Firebase Authentication account and profile, and remove your account identifier from active event, participant, download-ticket, and organization records. If you created a shared event, Tō3 transfers operational ownership to an eligible remaining host when possible; otherwise the event is archived and its creator is anonymized.

If you were the sole host of an event, Tō3 stops any recording still in progress and deletes that event's stored MP3 before completing account deletion. A recording from an event with other hosts may remain because those hosts continue to have an interest in the shared event. We remove your account identifiers from the shared event, but the recording may still contain your **voice** if you opted in and spoke while recording was active. We also delete your block list and reports you filed. Contact [rabbitholeapps26@gmail.com](mailto:rabbitholeapps26@gmail.com) to request exceptional removal of a shared recording. Some records, including moderation records needed to enforce a suspension, may be retained where law or safety requires.

---

## 9. Security

We use reasonable technical and organizational measures to protect information. No method of transmission or storage is completely secure.

---

## 10. Children’s privacy

Tō3 is **not directed to children under 13**, and we do not knowingly collect personal information from children under 13. If you believe a child has provided us information, contact us and we will take appropriate steps.

---

## 11. International transfers

If you access Tō3 from outside the United States, your information may be transferred to and processed in the United States and other countries where our providers operate. Where required, we use appropriate safeguards.

---

## 12. Changes

We may update this policy from time to time. We will post the new “Last updated” date at the top. Continued use after changes means you accept the updated policy.

---

## 13. Contact

Questions about this Privacy Policy, your data, or removal of a recording:

- **Email:** [rabbitholeapps26@gmail.com](mailto:rabbitholeapps26@gmail.com)
- **Legal hub:** [rabbitholeapps.com/legal](/legal/)
- **Tō3 app page:** [rabbitholeapps.com/apps/to3/](/apps/to3/)

---

**Tō3**: Live. Clear. Simple.  
Published by **Rabbit Hole Apps**.
