# DrmInfo universal APK build

GitHub Actions build of [seventhmoon/DrmInfo-Android](https://github.com/seventhmoon/DrmInfo-Android)
at tag **1.2.3**, as a single universal APK for Android TV boxes:
native libraries for `armeabi-v7a` (32-bit) and `arm64-v8a` (64-bit)
(plus `x86` / `x86_64`) are kept in one package. Minimum Android 7.0 (API 24).

Run the **Build DrmInfo universal APK** workflow manually from the Actions tab;
the signed APK is uploaded as the `DrmInfo-1.2.3-universal` artifact.

Notes:
- The upstream repo does not include the author's `google-services.json`,
  so the workflow writes a placeholder one; DRM inspection works offline.
- The APK is signed with a throwaway key generated in the workflow run,
  so uninstall any Play Store build first, and expect a signature-change
  prompt if you later install a build signed with a different key.
- DrmInfo itself is GPL-3.0; see the upstream repository.
