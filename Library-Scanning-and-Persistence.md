Elovaire builds a local music library from Android MediaStore and filesystem-backed metadata. The library layer separates scan state from content state so UI can observe what it needs without recomposing on unrelated progress updates.

## State model

```kotlin
data class LibraryContentState(
    val songs: List<Song> = emptyList(),
    val albums: List<Album> = emptyList(),
)

data class LibraryScanState(
    val permissionGranted: Boolean = false,
    val isLoading: Boolean = false,
    val scanProgress: Float = 0f,
    val errorMessage: String? = null,
)
```

The repository exposes read-only flows:

```kotlin
private val _contentState = MutableStateFlow(LibraryContentState())
private val _scanState = MutableStateFlow(LibraryScanState())
val contentState: StateFlow<LibraryContentState> = _contentState.asStateFlow()
val scanState: StateFlow<LibraryScanState> = _scanState.asStateFlow()
```

A combined `LibraryUiState` remains available for broad consumers.

## Permission lifecycle

```kotlin
fun onPermissionChanged(granted: Boolean) {
    _scanState.update { current ->
        current.copy(permissionGranted = granted, errorMessage = if (granted) current.errorMessage else null)
    }
    if (granted) {
        ensureMediaObserverRegistered()
        ensureMusicDirectoryObserver()
        bootstrapLibrary()
    } else {
        scanJob?.cancel()
        pendingTargetedIndexRefreshPaths.clear()
        musicDirectoryObserver?.stopWatching()
        unregisterMediaObserver()
    }
}
```

## Snapshot bootstrap

The repository loads the cached snapshot first, primes metadata cache, emits content, and then refreshes if the scanner signature changed.

```kotlin
val cachedSnapshot = withContext(Dispatchers.IO) { snapshotStore.load() }
if (cachedSnapshot != null) {
    scanner.primeMetadataCache(cachedSnapshot.snapshot.songs)
    _contentState.value = LibraryContentState(
        songs = cachedSnapshot.snapshot.songs,
        albums = cachedSnapshot.snapshot.albums,
    )
}
```

## Refresh and observers

MediaStore changes call `scheduleMediaRefresh()`, and event bursts are debounced:

```kotlin
refreshDebounceJob = scope.launch {
    delay(AUTO_REFRESH_DEBOUNCE_MS)
    refresh(forceMediaIndex = pendingIndexRefresh, showLoadingIndicator = false)
}
```

Keep scans on `Dispatchers.IO`, keep scan progress separate from content, debounce file observer bursts, and avoid full rescans when targeted refreshes are enough.
