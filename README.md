<div align="center">

# Walldo

**A modern, Material 3 Wallhaven client for Android.**

Browse, organize, and automatically cycle high-resolution wallpapers from [Wallhaven](https://wallhaven.cc) — built with Jetpack Compose, Dynamic Color, and background WorkManager automation.

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0+-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)

[Features](#-features) • [Screenshots](#-screenshots) • [Tech Stack & Architecture](#-tech-stack--architecture) • [Getting Started](#-getting-started) • [Disclaimer](#-disclaimer)

</div>

---

## ✨ Features

- **Discover & Search**
  - Browse curated feeds (**Toplist**, **Relevance**, **Favorites**, **Views**, **Date Added**) with infinite Paging 3 scrolling.
  - Filter wallpapers by **Category** (General, Anime, People), **Resolution**, **Aspect Ratio**, **Sorting**, and **Top Range**.
  - Explore clickable **Tags** on any wallpaper to dive deeper into similar artwork.

- **Collections & Cloud Sync**
  - Create, reorder (via drag-and-drop), and manage local wallpaper collections offline.
  - **Wallhaven Account Sync:** Sign in with your Wallhaven account to two-way sync your online collections, favorites, and additions seamlessly in the background.

- **Smart Auto-Wallpaper**
  - Automatically rotate wallpapers on a custom schedule (starting from every 15 minutes) from your chosen collection.
  - **Sequential or Random Order:** Cycle through a collection in order (with automatic wrap-around) or shuffle randomly.
  - **Battery & Data Friendly:** Optional constraints to only change wallpapers on **Unmetered Wi-Fi**, while **Charging**, or when the device is **Idle**.
  - **Quick Settings Tile:** Skip to the next wallpaper anytime straight from your Android Quick Settings shade.

- **Material You Design**
  - Built from the ground up with **Material 3** and **Dynamic Color** (Material You) that adapts to your system wallpaper, plus full Light and Dark theme support.
  - Edge-to-edge UI with a floating pill navigation bar and smooth spring animations.

---

## 📸 Screenshots

| Home & Discovery | Wallpaper Details | Collections | Auto-Wallpaper |
| :---: | :---: | :---: | :---: |
| ![Home Screen](screenshots/home.png) | ![Wallpaper Detail](screenshots/detail.png) | ![Collections](screenshots/collections.png) | ![Auto Wallpaper](screenshots/autowallpaper.png) |

---

## 🛠 Tech Stack & Architecture

Walldo is built with modern Android development practices and a reactive, offline-first architecture:

- **UI:** [Jetpack Compose](https://developer.android.com/jetpack/compose), [Material 3](https://m3.material.io/), Dynamic Color, Edge-to-Edge
- **Navigation:** [AndroidX Navigation 3](https://developer.android.com/guide/navigation) with multi-stack top-level tab state
- **Dependency Injection:** [Metro](https://github.com/ZacSweers/metro) compile-time DI
- **Async & Reactive Streams:** Kotlin Coroutines & Flow
- **Pagination:** [AndroidX Paging 3](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
- **Local Persistence:** [Room](https://developer.android.com/training/data-storage/room) (offline collections, sync outbox queue) & [Jetpack DataStore](https://developer.android.com/topic/libraries/architecture/datastore) (preferences & filter state)
- **Background Work:** [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager) with custom `WorkerFactory` (`AutoWallpaperWorker`, `CollectionSyncWorker`)
- **Image Loading:** [Coil 3](https://coil-kt.github.io/coil/)
- **System Integration:** Android `WallpaperManager` & `TileService` (Quick Settings Tile)

---

## 🚀 Getting Started

### Prerequisites
- Android Studio Ladybug / Meerkat or newer
- JDK 17+
- Android SDK 35+ (Min SDK 26+)

### Build & Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/walldo.git
