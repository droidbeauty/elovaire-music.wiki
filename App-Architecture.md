## Runtime structure

Elovaire is a single Android application module built with Kotlin and Jetpack Compose. `ElovaireApp` creates one `AppContainer` during application startup, and `MainActivity` renders the Compose root UI from that container.

```text
ElovaireApp
└── AppContainer
    ├── PreferenceStore
    ├── AppUpdateManager
    ├── PlaybackEffectsController
    ├── PlaybackManager
    │   └── MediaSession / ExoPlayer
    ├── PlaybackNotificationController
    └── LibraryRepository
        └── MediaStoreScanner
```

## State ownership

| Component | Responsibility |
| --- | --- |
| `PreferenceStore` | Persistent UI, collection and audio-processing preferences; favorites, playlists, play counts, recent items and search history |
| `LibraryRepository` | Permission-gated library state, cached snapshot startup, rescanning and refresh observation |
| `MediaStoreScanner` | File discovery, Android metadata extraction, quality text generation, albums and songs |
| `PlaybackManager` | ExoPlayer instance, queue, repeat/shuffle, playback progress, audio focus and output route coordination |
| `PlaybackEffectsController` | In-app audio processor settings and signal-altering-effect state |
| `PlaybackNotificationController` | Notification player attachment, artwork, controls and foreground-service coordination |
| `AppUpdateManager` | GitHub Releases lookup, APK download and install intent |

## UI composition

`MainActivity` provides edge-to-edge rendering, theme and text-size state collection, a cold-start splash and notification navigation into the player. `ElovaireRoot` owns navigation and screen composition for home, albums, playlists, search, player, equalizer, settings, changelog, about, album, library collection, genre and artist destinations.

## Persistence

The app stores user preferences with Android shared preferences. Library results are cached by the library snapshot store so cached songs and albums can render before optional metadata enrichment and signature-driven refresh work completes.

## Source references

- [`ElovaireApp.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/ElovaireApp.kt)
- [`AppContainer.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/core/AppContainer.kt)
- [`MainActivity.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/MainActivity.kt)
- [`ElovaireRoot.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/ui/screens/ElovaireRoot.kt)
