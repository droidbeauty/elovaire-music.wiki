Elovaire uses a lightweight app-container architecture instead of a large dependency injection framework. The application creates one `AppContainer`, and the container owns app-scoped services such as preferences, playback, library scanning, lyrics, updates, and notifications.

## Application entry point

`ElovaireApp` creates the dependency graph:

```kotlin
class ElovaireApp : Application() {
    lateinit var container: AppContainer
        private set

    override fun onCreate() {
        super.onCreate()
        container = AppContainer(this)
    }
}
```

`MainActivity` retrieves that container and passes it into the Compose root:

```kotlin
val app = application as ElovaireApp
val container = app.container

setContent {
    ElovaireTheme(...) {
        ElovaireRoot(container = container)
    }
}
```

## AppContainer responsibilities

`AppContainer` owns app-scoped objects:

```kotlin
val preferenceStore = PreferenceStore(applicationContext)
val appUpdateManager = AppUpdateManager(
    context = applicationContext,
    scope = appScope,
    preferenceStore = preferenceStore,
)
val lyricsService = LyricsService(applicationContext)
private val playbackEffectsController = PlaybackEffectsController()
val playbackManager = PlaybackManager(
    context = applicationContext,
    scope = appScope,
    audioProcessorsProvider = playbackEffectsController::audioProcessors,
    hasSignalAlteringEffects = playbackEffectsController::hasSignalAlteringEffects,
    initialRecentSongIds = preferenceStore.recentSongIds.value,
    initialRecentAlbumIds = preferenceStore.recentAlbumIds.value,
    onRecentPlaybackChanged = preferenceStore::setRecentPlaybackIds,
)
val libraryRepository = LibraryRepository(
    appContext = applicationContext,
    scanner = MediaStoreScanner(applicationContext),
    scope = appScope,
)
```

The container also wires cross-cutting behavior:

```kotlin
preferenceStore.eqSettings.collect { settings ->
    playbackEffectsController.updateSettings(settings)
    playbackManager.reevaluateAudioOutputPath()
}
```

and recent play-count updates:

```kotlin
playbackManager.nowPlayingState
    .map { it.currentSong?.id to it.currentSong?.albumId }
    .distinctUntilChanged()
    .collect { (songId, albumId) ->
        if (songId != null) preferenceStore.incrementSongPlayCount(songId)
        if (albumId != null) preferenceStore.incrementAlbumPlayCount(albumId)
    }
```

## Event flow

One-off events use `SharedFlow`. For example, notification intents request opening the player:

```kotlin
private val _openPlayerRequests = MutableSharedFlow<Unit>(
    extraBufferCapacity = 1,
    onBufferOverflow = BufferOverflow.DROP_OLDEST,
)
val openPlayerRequests: SharedFlow<Unit> = _openPlayerRequests.asSharedFlow()

fun requestOpenPlayer() {
    _openPlayerRequests.tryEmit(Unit)
}
```

## State ownership

| Area | Owner |
|---|---|
| Playback engine, queue, progress | `PlaybackManager` |
| Audio effects | `PlaybackEffectsController` |
| Local library | `LibraryRepository` |
| Lyrics lookup/cache | `LyricsService` / `LyricsRepository` |
| Preferences and playlists | `PreferenceStore` |
| Updates | `AppUpdateManager` |
| Screen-derived state | ViewModels |
| Local visual state | Compose |

When adding a new app-scoped service, add it to `AppContainer`, keep coroutine work in `appScope`, use `applicationContext`, expose immutable flows, and avoid Activity references.
