Elovaire is currently a single-module Android app, but the runtime behavior is more layered than the module count suggests. The codebase combines library ingestion, playback, DSP, lyrics, update delivery, and a large Compose UI shell inside `:app`.

## High-level structure

```text
elovaire-music/
|- app/
|  |- build.gradle.kts
|  |- src/main/
|  |  |- AndroidManifest.xml
|  |  |- java/
|  |  \- res/
|- buildSrc/
|  \- src/main/kotlin/AppBuildConfig.kt
|- gradle/libs.versions.toml
|- build.gradle.kts
|- settings.gradle.kts
\- README.md
```

## Module layout

The project still includes one Gradle module:

```kotlin
include(":app")
```

That means app bootstrap, UI, data access, playback, lyrics, updates, and settings all live inside `:app`.

## Package identity and source layout

Application identity is centralized in `buildSrc/src/main/kotlin/AppBuildConfig.kt`:

```kotlin
object AppBuildConfig {
    const val packageName = "elovaire.music.app"
}
```

The Kotlin package namespace is `elovaire.music.app.*`. Some source files still live under on-disk paths such as `app/src/main/java/com/elovaire/music/...`, so the filesystem layout does not fully mirror the declared package names. When moving files or refactoring packages, use the package declaration as the source of truth.

## Build configuration ownership

| File | Responsibility |
| --- | --- |
| `settings.gradle.kts` | Root project name, repositories, included modules |
| `gradle/libs.versions.toml` | Plugin and dependency versions |
| `buildSrc/src/main/kotlin/AppBuildConfig.kt` | Package name, `versionCode`, `versionName` |
| `app/build.gradle.kts` | Android SDK config, Compose, `BuildConfig`, dependencies, artifact naming |

## Runtime entry points

The Android manifest currently declares:

- `.ElovaireApp` as the `Application`
- `.MainActivity` as the launcher activity
- `.data.playback.PlaybackKeepAliveService` as the foreground playback service
- `.data.update.AppUpdateInstallReceiver` for `MY_PACKAGE_REPLACED`
- `androidx.core.content.FileProvider` for update-install file sharing

`MainActivity` is `singleTop`, portrait-only, and hosts the Compose UI tree.

## System boundaries

### 1. App bootstrap and dependency wiring

`AppContainer` wires together the long-lived app services:

- `PreferenceStore`
- `AppUpdateManager`
- `PlaybackEffectsController`
- `PlaybackManager`
- `PlaybackNotificationController`
- `LibraryRepository`

This is the closest thing the app has to a composition root.

### 2. Library system

The library system is built from:

- `MediaStoreScanner`
- `LibraryRepository`
- `LibrarySnapshotStore`

It reads device audio from `MediaStore`, enriches metadata with `MediaMetadataRetriever` and `MediaExtractor`, caches snapshots to disk, and auto-refreshes when indexed media or watched directories change.

### 3. Playback and DSP system

Playback is centered on `PlaybackManager`, with:

- Media3 / ExoPlayer
- `MediaSession`
- `PlaybackProgressController`
- `PlaybackNotificationController`
- `PlaybackEffectsController`
- USB audio helpers for direct playback and hardware volume

Signal processing is done through a custom `EqualizerAudioProcessor`, not Android's platform equalizer effect.

### 4. Lyrics system

Lyrics are handled separately from playback:

- `LyricsService`
- `LyricsRepository`
- `LyricsCache`
- `LocalLyricsResolver`
- `LrcLibLyricsProvider`
- `LyricsOvhProvider`
- `GeniusMetadataProvider`

The app prefers embedded or sidecar local lyrics first, then falls back to remote providers if network is available.

### 5. UI system

The Compose UI is concentrated in `ui/screens/ElovaireRoot.kt`, supported by:

- `ui/components/Artwork.kt`
- `ui/theme/*`
- `ui/motion/ElovaireMotion.kt`

Navigation, overlays, top bars, bottom navigation, settings, equalizer, search, playlists, and the full now-playing surface are all coordinated from this layer.

### 6. Update and release system

Update behavior is handled by:

- `AppUpdateManager`
- `AppUpdateInstallReceiver`
- `ChangelogRepository`
- `res/xml/changelog.xml`

Public distribution is GitHub Releases-based.

## Architecture guidance for contributors

- Keep library scanning and metadata enrichment out of UI code.
- Treat playback state as centralized infrastructure, not per-screen state.
- Keep versioning and release logic in the build/update layer.
- Avoid adding more cross-cutting responsibilities into `ElovaireRoot.kt` unless the flow is truly UI-shell level.
- If the app grows further, likely split points are `library`, `playback`, `lyrics`, `updates`, and `ui`.
