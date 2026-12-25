# PocketQwen

An Android application for running the Qwen2.5-0.5B-Instruct language model locally on supported Android devices. The app is built with Kotlin, Jetpack Compose and a JNI bridge to llama.cpp.

## Current status

- Native inference is implemented through `NativeAiRepository` and the `pocketqwen_native` library.
- The model is bundled as a GGUF asset in the APK and copied into app-private storage before loading.
- The current model target is Qwen2.5-0.5B-Instruct, quantized as Q4_K_M.
- The current Android build configuration targets `arm64-v8a`, Android API 24+, compile/target SDK 36.
- The app exposes performance modes, model initialization status, cancellation and native resource release.
- The separate `MockAiRepository` is a UI-preview/test implementation; it must not be presented as actual AI inference.

**Hardware note:** local inference is memory- and CPU-intensive. Actual performance depends on the Android device, available memory, thermal limits and model settings. Do not promise a specific tokens-per-second rate without measurements on named devices.

## Architecture

```text
app/src/main/java/com/pocketqwen/app/
  model/          Chat and conversation data models
  repository/     AiRepository, NativeAiRepository, MockAiRepository
  settings/       Local inference and appearance preferences
  ui/             Jetpack Compose screens and theme
  viewmodel/      Chat and settings state
app/src/main/cpp/ JNI bridge and native llama.cpp integration
app/src/test/     JVM unit tests
api/              Optional serverless search/report routes
docs/             Deployment, privacy and experiment notes
```

The normal model-inference path is local. Optional search and report routes are separate network features; they must remain clearly user-initiated and must be disclosed accurately in the privacy notice.

## Requirements

- Android Studio with the Android SDK platform/build tools used by the Gradle project
- JDK 17
- Android NDK 29.0.14206865
- CMake 3.22.1
- Gradle 8.11.1 (the CI workflow configures this version)
- A supported Android device or emulator; native inference is intended for ARM64 devices

## Build

The GitHub Actions workflow fetches a pinned llama.cpp revision, downloads the Qwen GGUF model and verifies its SHA-256 before building.

For a local build, ensure the required native source and model asset are present at the paths expected by the workflow, then run from the repository root:

```bash
./gradlew testDebugUnitTest assembleDebug
```

On Windows:

```powershell
.\gradlew.bat testDebugUnitTest assembleDebug
```

The debug APK is an install/test artifact, not a Play Store release. Release signing must be configured using the protected `POCKETQWEN_RELEASE_*` environment variables. Never commit a keystore or signing passwords.

## Tests

```bash
./gradlew testDebugUnitTest
```

The JVM tests include repository preview behavior and other app-level logic. CI also builds native code and Android APK variants. Passing JVM tests does not prove native inference works on every device; verify model load, memory use, cancellation, thermal behavior and long-generation stability on physical hardware.

## Privacy and network behavior

- The native inference repository is designed not to send prompts to a cloud service.
- Optional search sends the search query to the configured server route.
- Optional reports send the report payload to the configured HTTPS webhook.
- Do not embed server-side API keys in the Android APK.
- Review the privacy notice and Data Safety declaration against the exact features enabled in each release.

See [Deployment](docs/DEPLOYMENT.md) for the current release checklist and deployment caveats.
