# Jarvis Android rebuild (source project)

This is the first reconstruction pass based on the supplied HTML and APK. It is an Android Studio project, not a compiled APK.

## Included in this pass
- The separate supplied holographic HTML UI is installed as the WebView asset.
- English-only Gemini response instruction and British English TTS settings.
- Android speech recognition launch, TTS bridge, browser search, and a small allowlist of app-launch intents.
- An Accessibility Service declaration that is passive by default. It does not inspect screen contents or perform gestures.

## Important limitations
- The Android build environment used to prepare this project has Java but no Android SDK, Gradle, or adb, so an APK could not be compiled or installed here.
- Speech recognition language selection is delegated to Android's speech service; availability and Persian/English recognition depend on the installed recognizer. It is not guaranteed to auto-detect both languages in every device.
- Gemini requires the user's own API key, entered in the HTML settings. Never share that key.
- Opening apps and web search are implemented as explicit actions. Arbitrary phone control, silent recording, hidden access, and bypassing Android permissions are not included.
- Accessibility is currently a permission-gated passive service. Safe, narrowly scoped automation actions need to be added and tested one by one.
- The existing APK's original Java/Kotlin source is not included in the APK. This is a clean reconstruction, not a perfect source recovery.

## Build
Open this folder in Android Studio, allow it to install the required Android SDK and Gradle components, then choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**. The generated debug APK will be under `app/build/outputs/apk/debug/`.
