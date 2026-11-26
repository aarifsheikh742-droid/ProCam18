# ProCam 18 Ultra

An Android CameraX starter app with a premium dark camera UI, live camera preview, photo capture, video recording, front/rear switching, flash toggle, tap-to-focus, and device-supported zoom presets.

## Build the APK
1. Install Android Studio (latest stable) and Android SDK Platform 35.
2. Open this `ProCam18Ultra` folder in Android Studio.
3. Let Gradle sync and download dependencies.
4. Connect an Android phone with USB debugging enabled, or use an emulator with a camera.
5. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Android Studio creates the APK under `app/build/outputs/apk/debug/`.

## Notes
- This source project is not an Apple/iPhone product and does not use Apple's proprietary software.
- Actual zoom, flash, image quality, video quality, and camera features depend on the Android phone's hardware and CameraX support. A requested 0.5x/2x/5x zoom is clamped to the device's supported zoom range.
- Portrait, computational Night mode, Pro RAW, and true 4K/60 FPS controls are not implemented as universal features; these require device-specific camera capabilities and additional work.
- Camera and microphone permissions are requested at runtime. Photos and videos are saved in `Pictures/ProCam18Ultra` and `Movies/ProCam18Ultra`.
