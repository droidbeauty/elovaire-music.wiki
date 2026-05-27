This page reflects the current build configuration in the repository.

## Requirements

Recommended local environment:

- Android Studio with current AGP support
- JDK 17
- Android SDK Platform 37
- Git
- A physical Android device for realistic playback, permissions, notifications, and USB audio testing

The app currently builds with:

- `compileSdk = 37`
- `minSdk = 27`
- `targetSdk = 37`
- Java target `17`
- Kotlin JVM target `17`
- Android Gradle Plugin `8.13.2`
- Kotlin `2.3.20`

## Clone the repository

```bash
git clone https://github.com/droidbeauty/elovaire-music.git
cd elovaire-music
```

For a fork:

```bash
git clone https://github.com/YOUR_USERNAME/elovaire-music.git
cd elovaire-music
```

## Open in Android Studio

1. Open Android Studio.
2. Choose **Open**.
3. Select the `elovaire-music` folder.
4. Let Gradle sync finish.
5. Use the `app` run configuration.
6. Prefer testing on a real device with local music files.

## Optional local configuration

The build can inject an optional Genius access token for lyrics metadata canonicalization.

The token is read from the first available source in this order:

1. Gradle property `GENIUS_ACCESS_TOKEN`
2. Environment variable `GENIUS_ACCESS_TOKEN`
3. `local.properties`

The app still builds without a token. When no token is configured, Genius-based canonical matching is skipped and lyrics fall back to local sources plus the other remote providers.

## Command-line builds

Build a debug APK:

```bash
./gradlew assembleDebug
```

Build a release APK:

```bash
./gradlew assembleRelease
```

Build a release app bundle:

```bash
./gradlew bundleRelease
```

Run unit tests:

```bash
./gradlew testDebugUnitTest
```

Run connected instrumentation tests:

```bash
./gradlew connectedDebugAndroidTest
```

You can still run aggregate tasks such as `./gradlew test`, but the debug-specific task names are usually clearer when you are validating a local change.

## Current test coverage areas

The repository currently includes unit tests for:

- lyrics parsing and matching
- playback progress behavior
- custom equalizer DSP math
- spaciousness processing
- USB DAC volume parsing and math

Instrumentation coverage currently includes USB/bit-perfect playback paths on API 34.

## Output artifact naming

`app/build.gradle.kts` includes an `androidComponents` block that copies outputs to stable names based on `AppBuildConfig.packageName` and the build variant.

Examples:

```text
elovaire.music.app-debug.apk
elovaire.music.app-release.apk
elovaire.music.app-release.aab
```

This matters because update flows and release publishing assume predictable artifact names.

## Dependency management

Dependencies are defined through `gradle/libs.versions.toml`.

The current catalog includes versions for:

- AndroidX Core and Activity Compose
- Lifecycle runtime and runtime-compose
- Compose UI, Foundation, Animation, and Material 3
- Navigation Compose
- Media3 ExoPlayer, Extractor, UI, and Session
- Haze

Prefer updating versions in the version catalog rather than hardcoding them in module build files.

## Build constants

Version and package values are centralized in `buildSrc/src/main/kotlin/AppBuildConfig.kt`:

```kotlin
object AppBuildConfig {
    const val packageName = "elovaire.music.app"
    const val versionCode = 1053
    const val versionName = "1.9.3"
}
```

Update these values before cutting a release.

## Signing release builds

Do not commit:

- keystore files
- signing passwords
- local Gradle files containing secrets
- private release credentials

Keep signing material in local config or CI secrets.

## Practical setup notes

- If library access seems empty on device, check runtime media permissions first.
- If lyrics work inconsistently, verify whether a Genius token is configured before debugging remote matching.
- If USB playback behavior differs between devices, test on physical hardware; emulator behavior is not representative here.
