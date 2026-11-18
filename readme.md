# Sangeetha — Music, Karaoke & Reels Platform (v1.1.1)

<div align="left">
  <a href="https://github.com/NareshMRN/Sangeetha-releases/releases/latest">
    <img src="https://tachibanagenerallaboratories.github.io/images/badges/GitHub/get-it-on-github.png" width="160" alt="Get it on GitHub">
  </a>
  <a href="https://thesangeetha.vercel.app/download">
    <img src="https://img.shields.io/badge/Get_it_on-Website-0052FF?style=for-the-badge&logo=vercel" alt="Get it on Website">
  </a>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS">
  <img src="https://img.shields.io/badge/Version-v1.1.1-blue?style=for-the-badge" alt="Version 1.1.1">
</div>

---

## Overview

**Sangeetha** is a cross-platform music streaming, live karaoke recording, and short-form video reels application built with **Flutter**, **Node.js/Express**, and **MongoDB Atlas**. It features instant Over-The-Air (OTA) updates, on-device audio streaming, studio-grade background playback, and AI-powered playlist recommendations.

---

## Features in v1.1.1

* **Official iOS (iPhone/iPad) & Android Support:** Native experience on both platforms with background lock-screen audio, zero-latency streaming, and device notification controls.
* **Instant Over-The-Air (OTA) Updates:** Seamless patch updates delivered silently in real-time via Shorebird without requiring APK/IPA re-downloads.
* **Sangeetha Search Intelligence & AI Curation:** Intelligently matches searched songs across all user-created playlists and pairs them with automated Sangeetha AI collections.
* **Custom Storage & Cache Cleaner:** Granular controls in *Settings* to inspect and instantly purge cached songs, album art, and temporary data.
* **Karaoke Studio & Video Duets:** Record karaoke tracks with real-time lyrics syncing, vocal effects, and optional camera duet recording.
* **Short-Form Musical Reels:** Immersive vertical video feed with smooth vector transitions and direct music bookmarking.

---

## Download & Installation

### <img src="https://cdn.simpleicons.org/android/3DDC84" width="18" height="18" align="center" alt="Android" /> For Android Users:
1. Download the latest **`APK`** from [GitHub Releases](https://github.com/NareshMRN/Sangeetha-releases/releases/latest) or the [Official Download Page](https://thesangeetha.vercel.app/download).
2. Enable *"Install from unknown sources"* if prompted by your browser.
3. Tap the downloaded file to install. Future updates arrive automatically via OTA.

---

### <img src="https://cdn.simpleicons.org/apple/A2AAAD" width="18" height="18" align="center" alt="Apple" /> For iOS (iPhone & iPad) Users:
>[!NOTE]
>Follow the instructions below one by one. Properly complete each step; if you miss even one step, the application will not run.
1. Download **`Sangeetha.ipa`** from [GitHub Releases](https://github.com/NareshMRN/Sangeetha-releases/releases/latest).
2. Open **Safari** on your iPhone, search for **Apple Jr**, and go to the **Sign** section.
3. Upload `Sangeetha.ipa` in the Sign section and tap **Sign & Install** $\rightarrow$ tap **Install**.
4. Go to iPhone **Settings** $\rightarrow$ **General** $\rightarrow$ **VPN & Device Management**.
5. Tap the certificate name and tap **Trust**.
6. When prompted, tap **Restart**.
7. After your iPhone reboots, unlock your phone and tap **"Turn On" / "Install" / "Trust"** on the confirmation popup.
8. Open **Sangeetha** and start listening!

*(You can also use Sideloadly, AltStore, or TrollStore to install `Sangeetha.ipa`).*

---

## Tech Stack

* **Mobile App:** Flutter (Dart 3.7+), Riverpod, JustAudio, AudioService, Shorebird OTA
* **Backend:** Node.js, Express, MongoDB Atlas, Redis (Upstash), Socket.io
* **Frontend Web:** Next.js, React, CSS Modules, Vercel
* **Cloud & CI/CD:** GitHub Actions (macOS Cloud iOS IPA Builder), Render

---

## License & Releases
Maintained by [NareshMRN](https://github.com/NareshMRN). All releases are published at [Sangeetha-releases](https://github.com/NareshMRN/Sangeetha-releases).
