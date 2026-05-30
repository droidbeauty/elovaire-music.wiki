## Project configuration

Elovaire is a single-module Android application.

| Setting | Value |
| --- | --- |
| Root project | `Elovaire Music` |
| Application module | `:app` |
| Minimum Android version | Android 10 / API 29 |
| Target SDK | 37 |
| Compile SDK | 37 |
| JVM target | Java 17 / JVM 17 |
| Media3 version | 1.10.1 |

## Primary libraries

- Kotlin
- Jetpack Compose and Material 3
- Compose Navigation
- AndroidX Lifecycle
- AndroidX Media3 ExoPlayer, extractor, UI and session
- Haze for visual effects

## Building locally

```bash
git clone https://github.com/droidbeauty/elovaire-music.git
cd elovaire-music
./gradlew assembleDebug
```

Debug APK output is located under:

```text
app/build/outputs/apk/debug/
```

## Optional configuration

The build reads `GENIUS_ACCESS_TOKEN` from a Gradle property, environment variable or `local.properties`, and publishes it through `BuildConfig` for lyric metadata requests.

## Source references

- [`settings.gradle.kts`](https://github.com/droidbeauty/elovaire-music/blob/main/settings.gradle.kts)
- [`app/build.gradle.kts`](https://github.com/droidbeauty/elovaire-music/blob/main/app/build.gradle.kts)
- [`gradle/libs.versions.toml`](https://github.com/droidbeauty/elovaire-music/blob/main/gradle/libs.versions.toml)
- [`README.md`](https://github.com/droidbeauty/elovaire-music/blob/main/README.md)
