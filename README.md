# PixelSafe

**Hide. Protect. Reveal.**
*A clean, clinical-grade Android steganography studio that embeds secret messages inside images using lossless Red-channel LSB pixel manipulation.*

## Overview

**PixelSafe** transforms ordinary photos into discreet message carriers using **Least Significant Bit (LSB) Steganography**. Built with Jetpack Compose and Material 3 in a crisp blue-and-white clinical interface, PixelSafe makes hiding and revealing text inside PNG images effortless, accurate, and completely offline.

## Key Features

- **Embed Secret Text (Hide):** Select any gallery image, monitor real-time character capacity, and embed UTF-8 text into the Red-channel LSB.
- **Extract Hidden Text (Reveal):** Scan any PixelSafe PNG image with a precision optical sweep to recover embedded messages.
- **Live Capacity Meter:** Real-time character usage indicator calculated from image dimensions (`(Width × Height - 24) / 8`).
- **Lossless Gallery Export:** Saves encoded images as lossless PNG to `Pictures/PixelSafe/` using Android Scoped Storage (`MediaStore`).
- **One-Tap Clipboard Copy:** Quickly copy revealed messages with instant visual confirmation.
- **Offline & Private:** 100% on-device pixel processing with Kotlin Coroutines (`Dispatchers.Default` & `Dispatchers.IO`).

## Tech Stack

- **Language:** Kotlin 2.0
- **UI:** Jetpack Compose (Material 3)
- **Navigation:** Navigation Compose
- **Architecture:** MVVM (`PixelSafeViewModel` + `StateFlow`)
- **Typography:** Plus Jakarta Sans + JetBrains Mono
- **Min SDK:** 24 (Android 7.0) | **Target / Compile SDK:** 35

## Opening in Android Studio

1. Extract `PixelSafe-AndroidStudio.zip`.
2. Open **Android Studio** -> **Open** -> select the `PixelSafe` folder.
3. Allow Gradle Sync to complete (JDK 17+ recommended).
4. Click **Run** on an Android device or emulator (API 24+).

## Project Structure

```text
app/src/main/java/com/pixelsafe/app/
├── MainActivity.kt
├── PixelSafeViewModel.kt
├── SteganographyEngine.kt
└── ui/
    ├── components/
    │   └── PixelSafeComponents.kt
    ├── screens/
    │   ├── HomeScreen.kt
    │   ├── EncodeScreen.kt
    │   └── DecodeScreen.kt
    └── theme/
        ├── Color.kt
        ├── Theme.kt
        └── Type.kt
```
