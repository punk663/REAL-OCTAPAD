REAL OCTAPAD — Android Studio project
======================================

What this is
------------
A native Android wrapper around a locally bundled, touch-friendly octapad app.
It includes 8 playable pads, synthesized Indian/Western/electronic-style tones,
volume and pitch controls, a basic performance recorder, and an online direct-WAV
patch downloader. Downloaded WAV patches are stored privately on the device.

Important honesty note
----------------------
This is a starter Android project, not a finished commercial-grade instrument.
Built-in sounds are synthesized approximations, not authentic recorded tabla,
dhol, flute, piano or drum samples. Online patch import currently accepts direct
HTTPS WAV URLs (not streaming services, login-protected links, MP3 or ZIP files).
Only import audio you own or have permission to use.

Build an APK on Android phone only
----------------------------------
The project is designed for Android Studio. Building on an Android phone is not
supported by this project as supplied. You can use Android Studio on a computer,
or a compatible cloud Android build service, to compile it.

Build with Android Studio
-------------------------
1. Install Android Studio on a computer.
2. Extract REAL_OCTAPAD_Android_Project.zip.
3. In Android Studio choose Open and select the extracted project folder.
4. Allow Gradle sync and install the Android SDK platform requested (API 35).
5. Connect an Android phone with USB debugging enabled, or use an emulator.
6. Press Run to install a debug build.
7. For an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
8. For Google Play: Build > Generate Signed Bundle / APK > Android App Bundle.
   Create and securely keep your own signing key. Never share its password.

App identity
------------
Display name: REAL OCTAPAD
Application ID: com.ponkoj.real_octapad
Version: 1.0 (versionCode 1)
Minimum Android: Android 6.0 (API 23)

Before Play Store release
-------------------------
- Test on several Android devices and screen sizes.
- Replace synthesized approximations with licensed, authentic sample recordings.
- Add a proper icon, privacy policy, support contact and store screenshots.
- Review current Google Play target API, testing, account and policy requirements.
- Review the online WAV downloader and add suitable content/licensing safeguards.
- Do not upload until the app has been tested and signed for release.
