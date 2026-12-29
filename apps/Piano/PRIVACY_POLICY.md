# Privacy Policy — Piano

**App:** Piano (`com.rohpolabs.piano`)  
**Developer:** RohpoLabs  
**Effective Date:** December 29, 2026  
**Contact:** rohpolabs@gmail.com  

RohpoLabs builds **Piano** with privacy first. The app is designed to work **100% offline** on your device with minimal data footprint.

---

## 1. No Account Required
You do not need to sign up, register, log in, or provide a username or password to use **Piano**.

## 2. Information We Do Not Collect
In version 1.0, **Piano** does **not** request internet permission and does **not** collect, transmit, sell, or share any personal information, including:
- Name, email address, phone number, or contact list
- Precise or approximate location
- Microphone, camera, or biometric data
- Advertising IDs, analytics events, or crash telemetry sent to external servers
- Audio files, MIDI files, or SoundFont (`.sf2`) files that you import

## 3. Local Data & File Access
All user data stays **locally on your device** inside the app's private storage:
- **Settings & Preferences:** Layout, key width/height, transpose, metronome BPM, instrument choice, and practice preferences are saved locally on your device.
- **User-Selected Files (Android Storage Access Framework):** When you choose to import an audio file (`.mp3`, `.wav`, `.flac`), MIDI file (`.mid`), or custom instrument (`.sf2` or audio sample), Android's system file picker grants **one-time access only to the file you select**. The app does not request broad storage or media library permissions.
- **Offline Audio-to-Notes Transcription:** Song transcription runs **entirely on-device** using the bundled Basic Pitch (`nmp.onnx`) model and native audio engine. Your audio files are never uploaded to any server.
- **Temporary Files:** Temporary import copies created during file selection are deleted automatically after import completes, fails, or is cancelled.

## 4. Data Retention & Deletion
- You can delete any saved song or imported instrument at any time inside the app, which immediately removes its local files from device storage.
- Uninstalling **Piano** permanently deletes all locally stored songs, imported instruments, and preferences.

## 5. Third-Party Services
Version 1.0 of **Piano** does not integrate third-party advertising networks, cloud sync services, analytics SDKs, or external account providers.

*(Internal developer note — remove before publishing: update this section and the Google Play Data Safety form before shipping any future update that adds AdMob, Firebase Analytics, RevenueCat, or Google Play Billing.)*

## 6. Children's Privacy
**Piano** does not knowingly collect any personal information from anyone, including children under the age of 13.

## 7. Security
Because **Piano** stores data locally and does not transmit data over the internet, your imported files and preferences remain protected by your device's operating system security sandbox.

## 8. Changes to This Privacy Policy
We may update this Privacy Policy from time to time (for example, if new features such as cloud backup, ads, or optional subscriptions are added in future versions). Updates will be posted on this page with a revised Effective Date.

## 9. Contact Us
If you have any questions about this Privacy Policy, contact us at:  
**RohpoLabs** — rohpolabs@gmail.com

---

## Google Play Console Quick-Fill (Data Safety — v1.0 Offline)
- **Does your app collect or share any of the required user data types?** → **No**
- **Reason:** All processing (playback, SAF file import, and Basic Pitch transcription) runs locally on-device with no `INTERNET` permission.
