# LIVE TV v2.0 - Smart Android TV Experience 📺🚀

![v2](https://github.com/user-attachments/assets/6aaba002-dae3-4836-89e8-ffc15e9736a2)

A minimalist, ad-free, and high-performance Android TV application specifically designed for local Sri Lankan channels. This project focuses on solving common streaming frustrations through automation and user-centric logic.

## 📺 App Demo in Action
Watch how **LIVE TV v2.0** brings an intelligent, autonomous experience to Android TV with real-time error recovery and seamless navigation.

https://github.com/user-attachments/assets/f682b0d6-413a-4d8f-af7c-a694bea5333d

---

## 🌟 Key Features (v2.0 Update)

* **Smart Failure Handling:** Integrated `Player.Listener` to detect stream errors in real-time. The app automatically switches to the next available channel within 5 seconds, ensuring an uninterrupted "Leanback" experience.
* **Enhanced UI Feedback:** Custom-built status overlays with large, high-visibility text optimized for 10-foot viewing—no more guessing if the app is stuck.
* **Native D-Pad Navigation:** Fully optimized for standard TV remotes using `KEYCODE_DPAD_LEFT` and `KEYCODE_DPAD_RIGHT` for seamless channel surfing.
* **Media3 ExoPlayer Integration:** Leveraging the latest Media3 library for stable and snappy playback.

## 🛠️ Evolution Journey

- **v1.0 (Foundation):** Core streaming engine and basic D-Pad support.
- **Optimization Phase:** Refined buffer controls and UI responsiveness.
- **v2.0 (Intelligence):** Introduced autonomous failure recovery and advanced navigation logic.

## 🚀 How it Works

The app monitors the playback state. If a `PlaybackException` is caught, it triggers an automated sequence:
1. **Detects Error** ➔ 2. **Notifies User via Overlay** ➔ 3. **Auto-Switches to Next Stream**.

## 📱 Universal Compatibility
While primarily optimized for **Android TV Box** and **Smart TVs**, the app's core logic ensures solid performance and consistent streaming quality across **Mobile** and **Tablet** devices as well.

## 👤 Developer
**Malintha Amarakoon** 
