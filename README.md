# Cook Four Timers (Android)

A native Android four-timer cooking app. GitHub Actions builds an installable debug APK.

## Features
- Four independent countdown timers.
- Hours / minutes / seconds number wheels; tap a number to type it.
- Editable timer names and individual border colors.
- One-tap Start/Pause toggle on each timer.
- +30 seconds and +1 minute controls on every timer.
- Reset each timer or reset all four at once.
- Four distinct built-in cartoon-style alarm sounds, one per timer; alarms repeat until dismissed.
- Keeps the display awake while the app is open.
- Timer names, colors, and selected times are saved locally on the phone.

## Build the APK using GitHub (phone-friendly)
1. Download and extract this ZIP.
2. In GitHub, create a new repository (for example `cook-four-timers`).
3. Upload the **contents** of the extracted `CookFourTimers` folder to the repository's `main` branch. Make sure `.github/workflows/build-apk.yml` is included. If the GitHub upload screen hides `.github`, create the folders through GitHub's file editor or upload using the GitHub website's desktop mode.
4. Open the repository's **Actions** tab. Select **Build Android APK** and wait for the run to finish with a green check.
5. Open the completed workflow run. Near the bottom, under **Artifacts**, tap **Cook-Four-Timers-APK** to download the ZIP containing `app-debug.apk`.
6. Extract that downloaded artifact ZIP, tap `app-debug.apk`, and approve Android's prompt to install apps from that source if asked.

This is a real Android APK build, not a GitHub Pages website/PWA. You do not need to configure GitHub Pages.

## Notes
- The app does not need internet access after installation.
- The display stays on while this app is in the foreground. Android may still turn the display off if you leave the app or manually lock the phone.
- The countdowns run while the app is open. If Android force-stops the app or the phone reboots, an in-progress countdown is not guaranteed to keep running. Saved timer settings remain available when you reopen it.
- This first build is a debug APK, suitable for personal installation. It is not a Play Store release build.
