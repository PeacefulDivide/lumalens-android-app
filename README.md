# LumaLens: OLED Screen Dimmer

<p align="center">
  <img src="screenshots/lumalens-1.jpg" alt="LumaLens main screen with filter intensity and pixel-shift interval sliders" height="320"/>
  <img src="screenshots/lumalens-2.jpg" alt="LumaLens at 75 percent filter intensity on a dimmed screen" height="320"/>
  <img src="screenshots/lumalens-3.jpg" alt="LumaLens notification with quick intensity buttons" height="320"/>
  <img src="screenshots/lumalens-4.jpg" alt="LumaLens setup complete screen listing free and Pro features" height="320"/>
</p>
<p align="center">
  <em>The main screen, the filter at 75%, quick intensity buttons in the notification, and setup complete.</em>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.github.peacefuldivide.lumalens">
    <img src="badges/google-play-badge.svg" height="55" alt="Get LumaLens on Google Play"/>
  </a>
</p>

<p align="center">
  <a href="https://developer.android.com/">
    <img src="https://img.shields.io/badge/Platform-Android%2011%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform"/>
  </a>
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Language"/>
</p>

<p align="center">
  <a href="https://youtu.be/6lH9mDzKEDg">Watch the promo video on YouTube</a>
</p>

---

## The Problem
Even at the lowest brightness setting, many phone screens are still too bright in a dark room, and staring at them at night strains your eyes. Many dimming apps lay a gray tint over the screen, which washes out colors and on OLED panels still keeps every pixel lit.

**LumaLens** lowers the overall brightness of the screen past the system minimum. It draws a fine mesh of true black pixels over everything on screen, so part of the display is switched off and the rest stays sharp. It works system-wide, in every app and on the home screen.

---

## Features

* **Dimmer than your lowest brightness:** A true black pixel mesh dims the whole screen beyond the system brightness slider, with no flicker.
* **Choose your intensity:** Set how much of the screen is filtered with a slider, from 0% up to 94% with Pro.
* **Two filter styles:** **Classic**, the original mesh, and **Ultra Fine**, a 1-pixel mesh that stays easier to read at higher intensities.
* **Burn-in protection:** The mesh shifts by one pixel at a regular interval (every 2 minutes by default) so the same pixels are not always the ones switched off.
* **Notification controls:** Quick intensity buttons in an ongoing notification, kept in sync with the app.
* **Starts with your phone:** The filter comes back after a restart.
* **Phones and tablets:** The layout and filter work on both.
* **Lower power use on OLED:** Pixels covered by the mesh are off, so they draw no power.

---

## Free and Pro

| Feature | Free | Pro |
|---|:---:|:---:|
| Flicker-free pixel mesh dimming | ✅ | ✅ |
| Burn-in protection (pixel shifting) | ✅ | ✅ |
| Filter styles (Classic and Ultra Fine) | ✅ | ✅ |
| Filter intensity | Up to 50% | Up to 75% (Classic) or 94% (Ultra Fine) |
| Notification quick buttons | Standard | Adds 0% and 75% |
| Pixel-shift interval | 2 minutes | 30 to 600 seconds |

Pro is unlocked by installing the separate **[LumaLens Pro](https://play.google.com/store/apps/details?id=com.github.peacefuldivide.lumalens.pro)** app from Google Play. The free app keeps working on its own. The Pro app also has optional tips (coffee, lunch or pizza) through Google Play Billing for anyone who wants to support development.

---

## Private by Design

LumaLens has **no internet permission**, so it cannot send anything anywhere. There are no accounts, ads, analytics or tracking. The accessibility service is used only to draw the black pixel mesh on top of the screen; it does not read your screen content.

* [Privacy policy](https://peacefuldivide.github.io/lumalens-legal/)

---

## Engineering & Architecture

LumaLens is a native Android app written in Kotlin. The source code is not published here.

* **True black mesh rendering:** A custom `MeshDrawable` draws an ordered-dither (8x8 Bayer) pattern of solid `#000000` pixels with anti-aliasing and filtering turned off, so switched-off pixels are truly black on OLED panels. At 100% the shader is skipped and the screen is drawn solid black.
* **Two mesh sizes:** Classic cells scale with screen density. Ultra Fine cells are exactly one physical pixel, so the intensity is the true fraction of pixels switched off, and the lit pixels are spread evenly (at 94%, one pixel in every 4x4 block stays on).
* **Pixel shifting without gaps:** A handler loop moves the shader's local matrix by one pixel in a 4-step cycle, instead of moving the overlay window, so the overlay always covers the full screen and never leaves an uncovered edge.
* **Full-screen accessibility overlay:** The overlay (`TYPE_ACCESSIBILITY_OVERLAY`) clears its fit-insets types and sides, uses `LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS` and is anchored top-start, so it also covers 3-button navigation bars and display cutouts.
* **Notification that stays in sync:** Intensity changes from the notification are saved and synced back to the in-app slider. On Android 14 and later, where foreground-service notifications can be swiped away, the notification is posted again.
* **Pro check without a network:** The Pro unlock is a separate app. LumaLens confirms it is installed and compares the SHA-256 of its signing certificate before enabling Pro, so a look-alike package cannot unlock it. The main app needs no billing library or internet access for this.
* **Tips through Google Play Billing:** The Pro app offers optional tips as consumable in-app products. Each purchase is consumed after it completes, so a tip can be given more than once.
* **Limits enforced in the service:** Intensity limits are applied in the accessibility service as well as the slider, so a stale saved value or an out-of-range broadcast cannot go past the allowed range.
* **Edge-to-edge:** Both activities use `enableEdgeToEdge()` and handle insets for Android 15 and later, with layouts that fit tablets.
* **Battery-friendly:** No polling or background work beyond the overlay itself. Commands travel through lightweight `BroadcastReceiver`s.
* **Release quality:** R8 code shrinking and a signed app bundle.

---

## Tech Stack

* **Language:** 100% Kotlin
* **UI:** Material Components, ViewBinding, ConstraintLayout and Fragments with Navigation
* **Core APIs:** AccessibilityService, WindowManager, custom `Drawable` with `BitmapShader`, NotificationManager
* **Storage:** SharedPreferences
* **Billing (Pro app):** Google Play Billing Library

---

## Get LumaLens

* **[Get LumaLens on Google Play](https://play.google.com/store/apps/details?id=com.github.peacefuldivide.lumalens)**
* **[Get LumaLens Pro on Google Play](https://play.google.com/store/apps/details?id=com.github.peacefuldivide.lumalens.pro)**
* Website: [alttabtech.com/lumalens](https://alttabtech.com/lumalens)
* Support: [support@alttabtech.com](mailto:support@alttabtech.com)

LumaLens is published by **AltTab Technologies LLC** on Google Play, with optional tips in LumaLens Pro through **Google Play Billing**.

---

*Developed by [AltTab Technologies LLC](https://alttabtech.com)*

*Google Play and the Google Play logo are trademarks of Google LLC. YouTube is a trademark of Google LLC. LumaLens is not affiliated with or endorsed by Google.*
