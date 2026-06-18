# Elovaire Developer Wiki

Elovaire is a native Android music player for local music libraries. The codebase focuses on offline-first playback, MediaStore-based library indexing, Media3/ExoPlayer playback, Compose UI, local and remote lyrics, user playlists, audio effects, and device-aware output handling.

This wiki is written for developers who want to fork, maintain, debug, or extend the app. It describes how the current architecture works and where the important implementation seams are.

## Repository overview

The app is a Kotlin Android project built around:

- Jetpack Compose for UI.
- AndroidX Navigation Compose for routing.
- Android Media3 / ExoPlayer for playback.
- Media3 Session for notification/media-session integration.
- Android `MediaStore` plus filesystem observation for local library scanning.
- SharedPreferences-backed `StateFlow` settings.
- A lightweight manual dependency container.
- Screen-level ViewModels for higher-churn UI features such as search and now-playing.
- Custom audio processors for EQ/effects.
- USB/direct-output logic for a cleaner playback path when supported.

## Main source tree

Most app code lives under:

```text
app/src/main/java/com/elovaire/music/
```

Current package declarations use:

```kotlin
package elovaire.music.droidbeauty.app
```

Common areas:

```text
core/                 AppContainer and app-scoped dependencies
data/library/         MediaStore scanner, library repository, snapshots
data/lyrics/          local/remote lyrics lookup and cache
data/playback/        PlaybackManager, audio processors, notifications, USB/direct output
data/settings/        PreferenceStore and persisted user settings
data/update/          GitHub release update flow
domain/model/         Song, Album, Playlist, settings models
ui/screens/           root UI, ViewModels, screen composables
ui/motion/            shared motion helpers
ui/theme/             Compose theme, colors, typography
ui/components/        reusable UI pieces such as artwork
```

## Recommended reading order

1. [Build and Configuration](Build-and-Configuration.md)
2. [Application Architecture](Application-Architecture.md)
3. [State Management and MVVM](State-Management-and-MVVM.md)
4. [Playback and Audio Pipeline](Playback-and-Audio-Pipeline.md)
5. [Library Scanning and Persistence](Library-Scanning-and-Persistence.md)
6. [Lyrics Framework](Lyrics-Framework.md)
7. [UI, Navigation and Motion](UI-Navigation-and-Motion.md)
8. [Artwork, Blur and Rendering](Artwork-Blur-and-Rendering.md)
9. [Settings, Preferences and Playlists](Settings-Preferences-and-Playlists.md)
10. [Updates and Releases](Updates-and-Releases.md)
11. [Performance and Battery](Performance-and-Battery.md)
12. [Testing, Debugging and Forking](Testing-Debugging-and-Forking.md)

## Development philosophy

Elovaire keeps domain state outside composables whenever that state is shared, persistent, asynchronous, or performance-sensitive. Compose remains responsible for local visual state such as gestures, animations, focus, dialog visibility, and scroll state.

The app prefers explicit immutable UI state, `StateFlow` for shared state, `SharedFlow` for events, small screen-level state mappers, repositories/managers as source of truth, lifecycle-aware Compose collection, and feature-preserving refactors over broad rewrites.

## What to avoid in forks

Avoid these changes unless you have a clear reason:

- Do not turn visual components into ViewModels.
- Do not collect high-frequency playback progress at the root.
- Do not run library scans on the main thread.
- Do not make lyrics network lookup block player rendering.
- Do not claim universal bit-perfect playback; Android/device support varies.
- Do not add codecs without validating Android/Media3 support.
- Do not remove fallback behavior from playback, library, lyrics, or update flows.
