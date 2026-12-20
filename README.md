# CallFlow — GitHub Actions Auto-Builder (Android APK + Windows EXE)

Push this repository to GitHub to automatically build both **CallFlow-Windows.exe** and **app-debug.apk** for **$0** on GitHub's cloud servers (no Android Studio or heavy local SDKs needed).

## Quick Steps
1. Create a new repository on GitHub (e.g. `callflow-app`).
2. Upload all files inside this folder (make sure `.github/workflows/build-apk-exe.yml` is included!).
3. Open the **Actions** tab in your GitHub repo.
4. Wait ~3–5 minutes for both jobs (`Build Windows EXE` and `Build Android APK`) to turn green.
5. Click the completed run -> scroll down to **Artifacts** -> download `CallFlow-Windows-EXE` and `CallFlow-Android-APK`.
