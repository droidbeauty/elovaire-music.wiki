Elovaire has several resource-sensitive systems: playback progress, audio DSP, artwork, blur, library scanning, lyrics lookup, update checks, notifications, and Compose recomposition.

## Playback progress

Progress is high-churn state:

```kotlin
private val _progressState = MutableStateFlow(PlaybackProgressState())
val progressState: StateFlow<PlaybackProgressState> = _progressState.asStateFlow()
```

Collect it only in progress UI. Do not collect it in root navigation, library, search, settings, or artwork/backdrop surfaces.

## State slicing

Use the smallest flow needed:

```kotlin
val nowPlayingState: StateFlow<PlaybackNowPlayingState>
val transportState: StateFlow<PlaybackTransportState>
val queueState: StateFlow<PlaybackQueueState>
val volumeState: StateFlow<PlaybackVolumeState>
```

## Library scanning

Keep scanning on `Dispatchers.IO`, debounce observer bursts, use targeted refresh paths when possible, and keep scan state separate from content state.

## Artwork and blur

Decode near target size, reuse caches, avoid repeated retriever work, avoid blur on large changing trees, and keep progress from invalidating backdrops.

## Lyrics and updates

Use lyrics cache first, cancel obsolete requests, prefetch only current/nearby tracks, and keep update checks throttled and off startup-critical paths.

## Profiling tools

Use Android Studio CPU Profiler, Memory Profiler, Frame Timeline, Layout Inspector recomposition counts, JankStats, System Tracing, and batterystats for longer sessions.
