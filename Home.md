Welcome to the Elovaire developer wiki.

Elovaire is a native Android music player for local libraries. The current app is centered around `MediaStore`-backed library scanning, a custom Media3 playback stack, an artwork-first Compose UI, optional online lyrics lookup, and GitHub Releases-based update delivery.

This wiki is written against the current codebase as of version `1.9.3` (`versionCode = 1053`).

## Suggested reading order

1. [Project Architecture](Project-Architecture)
2. [Build and Development Setup](Build-and-Development-Setup)
3. [Media Library and Storage](Media-Library-and-Storage)
4. [Playback Architecture](Playback-Architecture)
5. [UI and Compose Structure](UI-and-Compose-Structure)
6. [Releases Version and Updates](Releases-Version-and-Updates)
7. [Contributing and Forking](Contributing-and-Forking)

## Project at a glance

Elovaire is currently built as a single Android app module using:

- Kotlin
- Jetpack Compose
- Android Media3 / ExoPlayer
- Android `MediaStore`
- Material 3
- Haze
- Gradle Kotlin DSL

The app is organized around six runtime systems:

1. Library ingestion and caching
2. Playback, queue, media session, and notifications
3. DSP and USB audio routing
4. Lyrics lookup and caching
5. Compose navigation and artwork-led UI
6. Release/update handling

## Main repository areas

| Area | Purpose |
| --- | --- |
| `app/` | Main Android application module |
| `app/src/main/java/` | Kotlin source for app, library, playback, update, lyrics, and UI code |
| `app/src/main/res/` | Drawables, XML config, changelog, about screen config, themes, strings |
| `buildSrc/` | Shared build constants such as `packageName`, `versionCode`, and `versionName` |
| `gradle/libs.versions.toml` | Gradle version catalog |
| `docs/` | Supplemental in-repo documentation |
| `renders/` | README and marketing visuals |

## Current developer expectations

- Test with real local audio files, not just emulators.
- Validate permission flows on both Android 13+ and Android 12L or lower.
- Treat playback, lyrics, update install, and USB DAC behavior as device-sensitive areas.
- Keep build/version values centralized instead of hardcoding them in multiple places.
