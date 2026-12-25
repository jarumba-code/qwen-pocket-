# Qwen Pocket

An Android application for running a compact Qwen language model locally on a mobile device. The project combines a Kotlin/Android interface with a native inference layer backed by llama.cpp.

> **Privacy boundary:** the native repository is designed for on-device inference. The mock repository is only a UI preview and does not run a language model. Verify the selected repository implementation in the installed build before making privacy claims about a particular release.

## Current capabilities

- Android chat interface and conversation/message models.
- Local model lifecycle controls: initialize, check status, cancel generation and release native resources.
- Performance modes that can reload the local model with different inference settings.
- A mock repository for previewing the chat UI without loading a model.
- Native CMake/NDK integration for the inference library.
- Gradle-based Android build and GitHub Actions build workflow.

## Model and device requirements

The app targets the bundled Qwen2.5-0.5B model path. Model files are large and are intentionally excluded from normal Git tracking; follow the project's model packaging instructions before producing a distributable APK.

Actual memory use and generation speed depend on the Android device, model quantization, context length and native build configuration. A successful APK build does not guarantee that inference will run on every device.

## Build

Requirements:

- Android Studio or Android SDK command-line tools
- A compatible JDK and Gradle version as configured by the project
- Android NDK and CMake for the native inference library

From the repository root:

```bash
./gradlew test
./gradlew assembleDebug
```

On Windows PowerShell:

```powershell
.\gradlew.bat test
.\gradlew.bat assembleDebug
```

Open the project in Android Studio for device/emulator deployment. The GitHub Actions workflow also builds the Android project; inspect its run and artifact status before treating a build as release-ready.

## Architecture

- **Android app:** Kotlin UI, app state and conversation models.
- **Repository boundary:** `AiRepository` separates the UI from local inference and mock preview behavior.
- **Native layer:** CMake/NDK integration exposes llama.cpp-backed inference through JNI.
- **Model lifecycle:** initialization, performance-mode changes, cancellation and release are managed by the native repository.

## Testing

Run the JVM unit tests with:

```bash
./gradlew test
```

Run Android lint where configured:

```bash
./gradlew lint
```

Native inference, device memory behavior, model packaging and APK installation still require device-level verification. Do not treat JVM unit tests alone as proof that the bundled model works on a physical phone.

## Repository hygiene

Generated build output, local SDK settings, credentials and large model binaries should not be committed. Build logs belong in CI artifacts or release attachments rather than the source tree.

## Status

This repository is an active development project. Before publishing a release, verify the model asset, native library packaging, supported Android ABIs, offline behavior, cancellation and memory use on real devices.
