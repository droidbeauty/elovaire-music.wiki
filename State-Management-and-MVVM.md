Elovaire uses a hybrid model: repositories and managers own domain/app state, ViewModels map that state into screen UI models, Compose owns local visual state, and one-off commands use event streams.

## ViewModel factory

The app uses a lightweight factory that receives `AppContainer`:

```kotlin
internal class ElovaireViewModelFactory(
    private val appContainer: AppContainer,
) : ViewModelProvider.Factory {
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        return when {
            modelClass.isAssignableFrom(SearchViewModel::class.java) -> {
                SearchViewModel(
                    libraryRepository = appContainer.libraryRepository,
                    preferenceStore = appContainer.preferenceStore,
                    playbackManager = appContainer.playbackManager,
                ) as T
            }
            modelClass.isAssignableFrom(NowPlayingViewModel::class.java) -> {
                NowPlayingViewModel(
                    playbackManager = appContainer.playbackManager,
                    lyricsService = appContainer.lyricsService,
                ) as T
            }
            else -> throw IllegalArgumentException("Unknown ViewModel class: ${modelClass.name}")
        }
    }
}
```

## SearchViewModel

`SearchViewModel` combines query UI state, library content, preference-backed search history, album play counts, and playback snapshots:

```kotlin
val uiState: StateFlow<SearchUiState> = combine(
    searchConfig,
    libraryRepository.contentState,
    preferenceStore.searchHistory,
    preferenceStore.albumPlayCounts,
    playbackSnapshot,
) { searchConfig, libraryContent, recentSearches, albumPlayCounts, playbackSnapshot ->
    val trimmedQuery = searchConfig.query.trim()
    val allMatchingSongs = buildMatchingSongs(
        query = trimmedQuery,
        songs = libraryContent.songs,
        sortMode = searchConfig.sortMode,
    )
    SearchUiState(
        query = searchConfig.query,
        recentSearches = recentSearches,
        allMatchingSongs = allMatchingSongs,
        matchingSongs = allMatchingSongs.take(20),
        matchingAlbums = buildMatchingAlbums(trimmedQuery, libraryContent),
        matchingArtists = buildMatchingArtists(trimmedQuery, libraryContent),
        currentSongId = playbackSnapshot.currentSongId,
        isPlaybackActive = playbackSnapshot.isPlaybackActive,
    )
}.distinctUntilChanged().stateIn(...)
```

The UI calls small action methods:

```kotlin
fun onQueryChange(query: String) {
    _query.value = query
    if (query.trim().isBlank()) {
        _showAllSongResults.value = false
        _showSearchSongSortOptions.value = false
    }
}
```

## NowPlayingViewModel

`NowPlayingViewModel` maps playback engine state into player-specific UI state:

```kotlin
val uiState: StateFlow<PlayerUiState> = combine(
    playbackManager.nowPlayingState,
    playbackManager.transportState,
    playbackManager.queueState,
    playbackManager.volumeState,
) { nowPlaying, transport, queue, volume ->
    PlayerUiState(
        currentSong = nowPlaying.currentSong,
        isPlaying = transport.isPlaying,
        transportShowsPause = transport.transportShowsPause,
        queue = queue.queue,
        currentIndex = queue.currentIndex,
        repeatMode = transport.repeatMode,
        shuffleEnabled = transport.shuffleEnabled,
        volume = volume.volume,
        sourceLabel = nowPlaying.sourceLabel,
    )
}.distinctUntilChanged().stateIn(...)
```

Mini-player state is intentionally smaller:

```kotlin
val miniPlayerUiState: StateFlow<MiniPlayerUiState> = combine(
    playbackManager.nowPlayingState,
    playbackManager.transportState,
) { nowPlaying, transport ->
    MiniPlayerUiState(
        currentSong = nowPlaying.currentSong,
        isPlaying = transport.isPlaying,
        transportShowsPause = transport.transportShowsPause,
    )
}
```

Progress stays separate so ticking progress does not rebuild the entire player model:

```kotlin
fun progressState(): StateFlow<PlaybackProgressState> = playbackManager.progressState
```

## What belongs in Compose

Keep these local: `LazyListState`, `Animatable`, drag offsets, pressed state, local menu visibility, local focus/keyboard state, sheet animation state, and one-screen-only dialog state.

Add a ViewModel when a screen combines multiple app state sources, derives expensive lists, owns async work, emits events, or coordinates persistence with UI actions.
