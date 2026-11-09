#  LumaLens: OLED Screen Dimmer

<p align="center">
  <img src="screenshots/main_ui.png" height="280" alt="LumaLens Dashboard UI" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="screenshots/notification.png" height="280" alt="Quick Settings & Notification Controller" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/Architecture-AccessibilityService-blue?style=for-the-badge" alt="Architecture" />
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.github.peacefuldivide.lumalens">
    <img src="https://img.shields.io/badge/Google_Play-LumaLens_(Free)-414141?style=for-the-badge&logo=google-play&logoColor=white" alt="LumaLens Free on Google Play" />
  </a>
  <a href="https://play.google.com/store/apps/details?id=com.github.peacefuldivide.lumalens.pro">
    <img src="https://img.shields.io/badge/Google_Play-LumaLens_Pro-Gold?style=for-the-badge&logo=google-play&logoColor=white" alt="LumaLens Pro on Google Play" />
  </a>
</p>

LumaLens is a production-grade Android utility engineered to protect AMOLED display panels against static image burn-in while drastically reducing eye strain in low-light environments. Utilizing a system-wide hardware overlay coupled with micro-pixel shifting, LumaLens optimizes display longevity without sacrificing system performance.

---

##  Live on Google Play
Experience the app live in action:
 **[Download LumaLens on the Google Play Store](https://play.google.com/store/apps/details?id=com.github.peacefuldivide.lumalens)**

---

##  Key Technical Features

* **True-Black Mesh Rendering (`MeshDrawable`):** Instead of a translucent grey overlay, LumaLens draws an ordered-dither (8x8 Bayer) mesh of solid `#000000` pixels, with anti-aliasing and filtering disabled, so the switched-off pixels are truly black on OLED panels. At 100% the shader is bypassed for solid black.
* **Two Filter Styles:** Choose between **Classic**, the original coarse mesh whose cells scale with screen density, and **Fine (1 pixel)**, where every cell is exactly one physical pixel so the intensity is the true fraction of pixels switched off. The Fine mesh stays easier to read at high intensities because the remaining lit pixels are spread evenly (at 94% exactly one pixel in every 4x4 block stays on). Classic is the default, so existing users keep the look they know.
* **Intensity Ranges:** Free: up to 50% in either style. Pro: Classic up to 75%, Fine up to 94%. The limit is enforced in the service as well as the slider, so a stale saved value or an out-of-range broadcast cannot exceed it. The filter starts at 0% on a fresh install so users can explore the settings.
* **Dynamic Pixel Shifting:** An automated handler loop shifts the mesh pattern by one physical pixel in a 4-step cycle at configurable intervals, spreading wear across the panel. The shift moves the shader's local matrix rather than the overlay view, so the overlay always covers the full screen and never leaves an uncovered edge column.
* **Notification Controller:** Quick intensity buttons live in an ongoing notification. Changes made there are saved and synced back to the in-app slider, and the notification is re-posted if the user swipes it away (Android 14+ allows dismissing foreground-service notifications). Locked buttons on the free tier open the Pro upgrade prompt.
* **System-Wide Accessibility Integration:** Operates cleanly as a foreground-bound `AccessibilityService`, ensuring persistent uptime and instantaneous responsiveness across all installed applications and launcher screens.
* **Dual-App Ecosystem & Licensing Architecture:** Features a modular monetization split utilizing a lightweight, signature-verified "Pro Unlocker" companion app communicating securely via internal package validation and the Google Play Billing API.
* **Zero-Overhead State Persistence:** Leverages asynchronous `SharedPreferences` caching and robust lifecycle management to ensure user preferences, intensity thresholds, and scheduling parameters survive cold application reboots seamlessly.

---

##  Engineering & Architecture Highlights

* **Android 11+ Compatibility:** Solved complex window layout constraints by overriding traditional system-bar padding protocols: the accessibility overlay (`TYPE_ACCESSIBILITY_OVERLAY`) clears its fit-insets types and sides, uses `LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS` and is anchored top-start, so it covers 3-button navigation bars and display cutouts.
* **Edge-to-Edge Ready:** Both activities opt in with `enableEdgeToEdge()` and handle insets for Android 15, deprecated status/navigation bar color APIs were removed from the themes, and the setup-complete screen sizes its card to its content so it lays out correctly on tablets.
* **Optimized Event-Driven Lifecycle:** Built to adhere to strict battery-efficiency standards—avoiding heavy polling loops or background telemetry, and relying instead on reactive event handlers and lightweight `BroadcastReceiver` command pipelines.
* **Production Security:** Hardened with custom R8/ProGuard obfuscation rules, custom signing configurations, and rigorous Google Play License Testing compliance.

---

##  Tech Stack

* **Language:** 100% Kotlin
* **UI Framework:** Material Components for Android, ViewBinding, ConstraintLayout, Fragments
* **Core APIs:** AccessibilityService, WindowManager, NotificationManager, Google Play Billing Library
* **Concurrency:** Kotlin Coroutines & Main-Thread Handlers

---

##  Developed By
*[AltTab Technologies LLC](https://alttabtech.com)*  
*Building performant, utility-driven Android software focused on hardware longevity and user privacy.*