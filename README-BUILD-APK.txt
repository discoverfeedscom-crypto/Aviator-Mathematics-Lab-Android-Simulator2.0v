AVIATOR MATHEMATICS LAB - ANDROID PROJECT
Version 2.0 | Package: com.aviatormath.lab

This Android Studio project wraps the existing Aviator Mathematics Lab simulator
inside a native Android WebView shell. The simulator itself is bundled locally;
it does not need a website, login, betting account, or internet permission.

BUILD LOCALLY WITH ANDROID STUDIO
1. Install Android Studio on a computer.
2. Open this folder (the folder containing settings.gradle).
3. Allow Gradle sync. Use JDK 17 and install Android SDK Platform 35 if prompted.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio creates the installable debug APK at:
   app/build/outputs/apk/debug/app-debug.apk
6. Transfer that APK to your Android device and install it. Android may ask you
to allow installation from that file manager/browser.

BUILD APK USING GITHUB ACTIONS
1. Open your existing repository: discoverfeedscom-crypto/Aviator-Mathematics-Lab-Android.
2. Upload/replace the repository files with the contents of this project folder,
   keeping the .github/workflows/build-apk.yml workflow at the repository root.
3. Open the repository Actions tab and select "Build Android APK".
4. Open the latest successful workflow run.
5. Download the artifact named Aviator-Mathematics-Lab-v2.0-APK. It contains
   app-debug.apk. Download and extract it on your Android device to install.

TECHNICAL NOTES
- Minimum Android version: Android 6.0 (API 23).
- Compile/target SDK: 35.
- Gradle: 8.11.1; Android Gradle Plugin: 8.9.2; Java: 17.
- The GitHub Actions build is a debug-signed APK for personal testing. A
  Play-Store release requires a separately configured release signing key.
- The simulator uses a hypothetical probability model; it does not predict
  actual Aviator outcomes and is not connected to a betting service.


Version 2.0 includes:
- Model-based target probabilities and simulated-sample hit rate with Wilson 95% interval.
- Historical multiplier analyzer (manual paste; descriptive statistics only).
- Bankroll exposure calculator and illustrative losing-streak probability.
- 10,000- and 100,000-round simulation controls.
- Original V1 simulator, charts, recent rounds and UGX strategy calculator retained.

The model is illustrative only. It is not Aviator's verified algorithm, has no live-game connection, and cannot predict future rounds. Historical results do not change the probability of an independent next round.


UPGRADING AN EXISTING INSTALLATION
This build keeps the same Android application ID. However, Android only allows
an in-place update when the APK is signed with the same certificate as the
installed app. A fresh GitHub Actions debug build may use a different debug key;
if Android reports a signature conflict, back up anything needed and uninstall
V1.0 before installing V2.0. Future upgrades should use one persistent signing
key. The app currently stores simulation data in memory, so resetting it clears
the simulated session.
