# Privacy Policy — Draw Music

Effective Date: November 14, 2026  
Last Updated: November 14, 2026  
Developer: Rohpo Labs  
Contact Email: rohpolabs@gmail.com  
Official Website: https://rohpolabs.in  
Application ID: com.rohpolabs.drawmusic  

---

## 1. Introduction
Draw Music ("we", "our", or "us"), developed by Rohpo Labs, is an interactive creative music-making and visual canvas application. Draw Music enables users to compose looping musical melodies by drawing colorful strokes mapped to musical instruments, notes, and rhythmic steps.

This Privacy Policy explains how Draw Music handles your information, our strict on-device data processing approach, and how third-party services (such as Google AdMob, Google Firebase, and RevenueCat) function within the application ("App").

Please read this policy carefully. By installing or using Draw Music, you agree to the practices described in this Privacy Policy. If you do not agree with this policy, please do not use the App.

---

## 2. Information We Collect and How It Is Handled

### 2.1 Information Stored Locally on Your Device Only (100% Private)
The vast majority of data you generate while using Draw Music is created, processed, and stored exclusively on your device's local application storage. We do not transmit your creative artwork, musical compositions, or personal files to our servers or any third-party storage:

- Drawing Strokes & Vector Paths: Coordinates, line segments, colors, stroke thicknesses, and zoom levels created on the canvas.
- Musical Compositions & Sequences: Musical note events, selected musical scales, root keys, tempo (BPM), instrument assignments, and loop parameters.
- Saved Projects & History: Project titles, creation dates, and local project state saved in your History library.
- Imported Reference Photos: Images you choose to import from your photo gallery as tracing or drawing backgrounds remain stored exclusively within the local app sandbox.
- Exported Audio and Video Files: Lossless WAV audio files and MP4 video recordings that you choose to export are generated on-device and saved directly to your device storage or shared through Android's native system share sheet.

We have no access to your drawings, audio compositions, or imported photos. This data lives only on your device and will be permanently removed if you delete the project, clear the app's data in Android settings, or uninstall the App.

---

### 2.2 Information Collected Automatically (Anonymous Diagnostics & Analytics)
We integrate Google Analytics for Firebase to collect non-personally identifiable diagnostic and operational telemetry. This data allows us to understand app stability, identify device-specific performance bottlenecks, and fix crashes:

- Telemetry Collected:
  - App open events, active session durations, and screen transitions.
  - Device hardware model, manufacturer, and Android operating system version.
  - App version and build number.
  - Coarse geographic region (country-level only; no precise GPS or location coordinates).
  - Anonymous crash diagnostics (system state and stack traces if an error occurs).
- What We DO NOT Track:
  - We do not log individual user identities or account profiles.
  - We do not record or analyze what notes you draw, what songs you compose, or what images you import.
  - All analytics metrics are aggregated and cannot be used to identify you personally.

---

### 2.3 Advertising Data (Free Tier Users Only)
In the free version of Draw Music, advertisements are delivered by Google AdMob to support ongoing development:
- AdMob serves standard banner ads (320x50) in non-intrusive screen areas, occasional interstitial ads during screen transitions (governed by a strict 4-minute cooldown and 3-screen interval guardrail), and optional rewarded/interstitial ads for daily instrument previews.
- Data Collected by AdMob:
  - Android Advertising ID (AAID).
  - General device information, network provider, and non-precise IP location.
  - Ad interaction metrics (views, impressions, clicks).
- Consent Management (UMP): In regions requiring consent (such as the European Economic Area, the UK, and California), Draw Music displays Google's certified User Messaging Platform (UMP) consent dialog. You can manage or revoke your consent preferences at any time.
- Opt-Out: You can reset or delete your Android Advertising ID at any time in your device settings under:  
  `Settings → Google → Ads → Delete advertising ID` or `Opt out of Ads Personalization`.
- Ad-Free Option: Users who subscribe or upgrade to Draw Music Pro enjoy an entirely ad-free experience; all AdMob SDK requests are disabled for Pro users.

---

### 2.4 Subscription and Payment Data (Draw Music Pro)
Payments for Draw Music Pro are processed securely through the Google Play Store using RevenueCat as our in-app purchase infrastructure:
- No Financial Data Collected: Rohpo Labs never receives, sees, or stores your credit card details, bank account numbers, or billing addresses. All billing is handled directly by Google Play.
- Data Handled by RevenueCat: RevenueCat receives an anonymous app user ID, Google Play purchase receipt tokens, and subscription active/expired status to unlock premium features (all signature instruments, full chromatic scale, accidental root keys, arpeggios, and ad-free usage).
- RevenueCat operates under its own privacy policy: [https://www.revenuecat.com/privacy](https://www.revenuecat.com/privacy).

---

### 2.5 What We NEVER Collect
To provide complete transparency, Draw Music does NOT collect, request, or monitor:
- Any microphone audio or voice recordings (Draw Music does not request the `RECORD_AUDIO` permission).
- Any camera access (Draw Music does not require camera hardware).
- Your personal contacts, address book, or phone numbers.
- Your precise GPS location.
- Your personal identity, email address (unless you voluntarily contact support), or social media credentials.

---

## 3. Purpose and Legal Basis for Processing

| Purpose | Data Category | Legal Basis (GDPR / Applicable Law) |
| :--- | :--- | :--- |
| Render canvas, playback music & export files | Locally stored drawing & audio data | Contract Performance / App Functionality |
| Diagnose crashes and optimize performance | Anonymous Firebase telemetry | Legitimate Interest |
| Deliver non-intrusive advertisements (Free tier) | Android Advertising ID, ad impressions | User Consent / Legitimate Interest |
| Fulfill and restore Draw Music Pro purchases | Google Play purchase tokens | Contract Performance |
| Customer support inquiries | Email address and message (if user emails us) | User Consent / Legitimate Interest |

---

## 4. Data Sharing and Third-Party Service Providers
We do not sell, rent, or trade your personal information. We share minimal necessary data only with trusted infrastructure providers required to operate the application:

| Service Provider | Purpose | Data Handled | Privacy Policy Link |
| :--- | :--- | :--- | :--- |
| Google Firebase | Performance & crash diagnostics | Anonymous telemetry, device model, OS version | [policies.google.com/privacy](https://policies.google.com/privacy) |
| Google AdMob | Advertising for free users | Advertising ID, ad interactions, device data | [policies.google.com/technologies/ads](https://policies.google.com/technologies/ads) |
| RevenueCat | In-app purchase & subscription validation | Google Play purchase tokens, entitlement status | [revenuecat.com/privacy](https://www.revenuecat.com/privacy) |
| Google Play Services | App distribution & billing framework | In-app billing authentication, device compatibility | [play.google.com/about/play-terms](https://play.google.com/about/play-terms/) |

We may also disclose information if strictly required by applicable law, court order, or governmental regulation to protect the rights, property, or safety of Rohpo Labs, our users, or the public.

---

## 5. Device Permissions Explained
Draw Music requests only the minimum set of permissions necessary to function on Android:

| Permission | Technical Reason |
| :--- | :--- |
| `INTERNET` | Required to display advertisements for free users, verify Draw Music Pro purchases with Google Play / RevenueCat, and transmit anonymous crash diagnostics. |
| `ACCESS_NETWORK_STATE` | Allows the app to detect whether an active internet connection exists before initiating ad or purchase requests, preventing unnecessary battery drain and network timeouts. |
| Photo / Media Access (System Picker) | When you voluntarily tap "Add Reference Image" to trace an image, Android's secure Photo Picker grants read-only access only to the single photo you explicitly select. The app cannot view or scan any other photos on your device. |

*Note: Draw Music does not require permissions for Microphone (`RECORD_AUDIO`), Camera, Location, Contacts, SMS, or Phone State.*

---

## 6. Data Security
- Local Application Sandbox: Your drawing projects and settings are isolated within the Android application sandbox, protected by device-level OS security controls.
- Encrypted Transmission: All communications with third-party services (Google Firebase, AdMob, RevenueCat) utilize industry-standard TLS (Transport Layer Security) encryption.
- No Cloud Storage Vulnerabilities: Because Rohpo Labs does not host centralized user databases or servers holding your artwork, your compositions cannot be breached or accessed remotely from our systems.

---

## 7. Children's Privacy
Draw Music is designed for general audiences and creative individuals of all ages. We do not knowingly collect personal information from children under the age of 13 (or 16 in the European Economic Area). 

If you are a parent or legal guardian and believe that your child has provided us with personal information, please contact us immediately at rohpolabs@gmail.com. We will promptly take steps to delete any such data from our systems and service provider records.

---

## 8. Your Rights and Choices

### For All Users:
- Local Data Erasure: You can delete any saved drawing project directly within the App's History screen. To wipe all local app data, navigate to Android `Settings → Apps → Draw Music → Storage → Clear Data`.
- Ad Personalization Control: You can reset your Advertising ID or opt out of personalized advertising at any time via Android `Settings → Google → Ads`.

### European Economic Area (EEA) and UK Users (GDPR):
Under the General Data Protection Regulation, you have the right to:
- Access, rectify, or erase any personal data held about you.
- Restrict or object to processing of your data.
- Withdraw previously given consent for advertising at any time through the in-app consent preferences.

### California Users (CCPA / CPRA):
Under the California Consumer Privacy Act, California residents have the right to:
- Know what categories of personal information are collected.
- Request deletion of personal information.
- Opt-out of the sale or sharing of personal information. Rohpo Labs does not sell personal information.
- Non-discrimination for exercising your privacy rights.

To exercise any of these rights, please contact us at rohpolabs@gmail.com. We will respond within 30 days.

---

## 9. Changes to This Privacy Policy
We may periodically update this Privacy Policy to reflect app enhancements, legal requirements, or service provider modifications. When changes are made:
- The "Last Updated" date at the top of this policy will be revised.
- For material changes, we will provide notice through an in-app banner or update notification prior to the change taking effect.
- Your continued use of Draw Music after the effective date of an updated policy constitutes your agreement to the revisions.

---

## 10. Contact Us
If you have any questions, suggestions, or concerns regarding this Privacy Policy, your data, or our practices, please reach out to us:

Rohpo Labs  
Email: rohpolabs@gmail.com  
Website: https://rohpolabs.in  
Response Time: Within 30 business days
