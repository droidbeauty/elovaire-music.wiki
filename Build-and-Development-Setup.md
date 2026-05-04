This page explains how to set up Elovaire locally, build it, and understand the most important Gradle configuration.

## Requirements

Recommended environment:

- Android Studio with recent Android Gradle Plugin support
- JDK 17
- Android SDK with compile SDK 37 installed
- Git
- A physical Android device for realistic media-library and playback testing

The app currently uses:

- `compileSdk = 37`
- `minSdk = 27`
- `targetSdk = 37`
- Java/Kotlin JVM target 17

## Clone the repository

```bash
git clone https://github.com/droidbeauty/elovaire-music.git
cd elovaire-music
```

Or, for a fork:

```bash
git clone https://github.com/YOUR_USERNAME/elovaire-music.git
cd elovaire-music
```

## Open in Android Studio

1. Open Android Studio.
2. Choose **Open**.
3. Select the cloned `elovaire-music` folder.
4. Let Gradle sync finish.
5. Select the `app` run configuration.
6. Run on an emulator or physical device.

A physical device is recommended because the app depends heavily on local audio files, Android media permissions, notification behavior, and system playback integration.

## Build from command line

Build a debug APK:

```bash
./gradlew assembleDebug
```

Build a release APK:

```bash
./gradlew assembleRelease
```

Build an Android App Bundle:

```bash
./gradlew bundleRelease
```

Run unit tests:

```bash
./gradlew test
```

Run connected Android tests:

```bash
./gradlew connectedAndroidTest
```

## Output file naming

The app build script includes a custom `androidComponents` block that copies generated APK/AAB outputs to predictable names:

```text
elovaire.music.app-debug.apk
elovaire.music.app-release.apk
elovaire.music.app-release.aab
```

The file name is based on:

```kotlin
AppBuildConfig.packageName
```

and the build variant/build type.

This helps release automation because generated artifacts have cleaner names than the default Gradle output names.

## Dependency management

Dependencies are defined through the Gradle version catalog:

```text
gradle/libs.versions.toml
```

The app currently uses catalog aliases for:

- AndroidX Core KTX
- Activity Compose
- Lifecycle runtime and Compose lifecycle integration
- Compose UI, Foundation, Animation, Material 3, tooling
- Navigation Compose
- Android Media3 ExoPlayer, Extractor, UI, Session
- Haze

When updating dependencies, prefer changing versions in the version catalog instead of hardcoding versions inside `app/build.gradle.kts`.

## Build constants

Version and package values are centralized in:

```text
buildSrc/src/main/kotlin/AppBuildConfig.kt
```

Current values are shaped like:

```kotlin
object AppBuildConfig {
    const val packageName = "elovaire.music.app"
    const val versionCode = 1025
    const val versionName = "1.7"
}
```

Update these values before cutting a new release.

## Signing release builds

Do not commit keystores, passwords, or signing credentials.

For personal release builds, configure signing locally through one of these approaches:

- Android Studio signing configuration
- local `gradle.properties`
- environment variables
- a private CI secret store

Keep signing data outside the repository.

## Troubleshooting

### Gradle sync fails

Check that the installed Android SDK supports the compile SDK used by the project. Also confirm that Android Studio is using a compatible JDK, preferably JDK 17.

### App installs but cannot see local music

Check Android media permission behavior for the Android version being tested. Android 13+ uses `READ_MEDIA_AUDIO`; older versions use `READ_EXTERNAL_STORAGE`.

### Release APK does not install

If using a locally built release APK, make sure it is signed correctly. Android will not install unsigned release packages.
