Elovaire resolves lyrics through a layered service/repository model. The player UI talks to `NowPlayingViewModel`; the ViewModel talks to `LyricsService`; the service delegates to `LyricsRepository`.

## Public service

```kotlin
class LyricsService(context: Context, ioDispatcher: CoroutineDispatcher = Dispatchers.IO) {
    private val repository = LyricsRepository(
        appContext = context.applicationContext,
        ioDispatcher = ioDispatcher,
    )

    fun cachedLyrics(song: Song, includeNotFound: Boolean = true): LyricsResult? =
        repository.cachedLyrics(song, includeNotFound)

    suspend fun fetchLyrics(
        song: Song,
        allowCachedNotFound: Boolean = true,
        lookupMode: LyricsLookupMode = LyricsLookupMode.Full,
    ): LyricsResult = repository.fetchLyrics(song, allowCachedNotFound, lookupMode)
}
```

## Provider order

`LyricsRepository` owns cache, local resolver, LRCLIB, Genius metadata/search, and lyrics.ovh fallback.

```kotlin
query(lrcLibLyricsProvider)?.let { return@coroutineScope it }

if (geniusLyricsProvider.isConfigured()) {
    query(geniusLyricsProvider, MAX_GENIUS_QUERY_VARIANTS)?.let { return@coroutineScope it }
}

query(lyricsOvhProvider, 2)
```

## Visibility-driven loading

Lyrics load only when lyrics UI is visible:

```kotlin
private val lyricsVisible = MutableStateFlow(false)

fun setLyricsVisible(visible: Boolean) {
    lyricsVisible.value = visible
}
```

If the UI does not call `setLyricsVisible(true)`, `lyricsUiState` emits `Hidden`:

```kotlin
if (!request.visible || request.song == null) {
    emit(LyricsUiState.Hidden)
    return@flow
}
```

## Active line state

Active line is separate from lyrics content and derives from playback progress:

```kotlin
val activeLyricsLineIndex: StateFlow<Int> = combine(
    lyricsUiState,
    playbackManager.progressState,
) { lyricsState, progressState ->
    (lyricsState as? LyricsUiState.Ready)
        ?.payload
        ?.takeIf { it.isSynced }
        ?.currentLineIndexAt(progressState.displayPositionMs, 0L, 0L)
        ?: -1
}
```

## Integration checklist

- Collect `lyricsUiState` in the actual lyrics UI.
- Collect `activeLyricsLineIndex` in the lyrics UI.
- Call `setLyricsVisible(true)` when the lyrics panel/overlay/full-player lyrics area is shown.
- Call `setLyricsVisible(false)` when hidden/disposed.
- Verify local `.lrc`, embedded lyrics, LRCLIB, Genius token fallback, and lyrics.ovh fallback.
