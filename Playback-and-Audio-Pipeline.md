Playback is centered on `PlaybackManager`. It owns the Media3 `ExoPlayer`, queue state, transport state, progress state, media session, audio focus, notification integration, route handling, direct-output evaluation, and volume behavior.

## Playback state

The broad state is `PlaybackUiState`, while consumers use narrower flows:

```kotlin
val nowPlayingState: StateFlow<PlaybackNowPlayingState>
val transportState: StateFlow<PlaybackTransportState>
val queueState: StateFlow<PlaybackQueueState>
val volumeState: StateFlow<PlaybackVolumeState>
val recentPlaybackState: StateFlow<RecentPlaybackState>
```

`nowPlayingState` maps from the broad snapshot:

```kotlin
val nowPlayingState: StateFlow<PlaybackNowPlayingState> = state
    .map { snapshot ->
        PlaybackNowPlayingState(
            currentSong = snapshot.currentSong,
            sourceLabel = snapshot.sourceLabel,
            audioSessionId = snapshot.audioSessionId,
        )
    }
    .distinctUntilChanged()
    .stateIn(...)
```

## Player construction

```kotlin
private fun createPlayer(enableSignalProcessing: Boolean): ExoPlayer {
    val configuredPlayer = ExoPlayer.Builder(appContext)
        .setRenderersFactory(
            ElovaireRenderersFactory(
                appContext,
                if (enableSignalProcessing) audioProcessorsProvider() else emptyArray(),
            )
                .setEnableAudioFloatOutput(false)
                .setEnableDecoderFallback(true)
                .setExtensionRendererMode(DefaultRenderersFactory.EXTENSION_RENDERER_MODE_PREFER),
        )
        .setMediaSourceFactory(mediaSourceFactory)
        .setAudioAttributes(playbackAudioAttributes, false)
        .setWakeMode(C.WAKE_MODE_LOCAL)
        .setHandleAudioBecomingNoisy(true)
        .build()
}
```

`enableSignalProcessing` controls whether app audio processors are installed. Direct/clean output uses an empty processor array.

## Media session and notification launch

The media session points notification taps back to `MainActivity`:

```kotlin
Intent(context, MainActivity::class.java).apply {
    flags = Intent.FLAG_ACTIVITY_SINGLE_TOP or Intent.FLAG_ACTIVITY_CLEAR_TOP
    putExtra(EXTRA_OPEN_PLAYER_FROM_NOTIFICATION, true)
}
```

The activity consumes that extra and emits `container.requestOpenPlayer()`.

## Audio route callbacks

USB route changes schedule audio path reevaluation:

```kotlin
if (addedDevices.hasUsbOutputDeviceChange()) {
    refreshUsbAudioOutputState()
    scheduleAudioPathReevaluation("audio-device-added", AUDIO_PATH_REEVALUATION_DELAY_MS)
}
```

Media3 audio track initialization feeds the direct-output evaluator:

```kotlin
bitPerfectUsbManager.updateCurrentAudioTrackConfig(audioTrackConfig)
scheduleAudioPathReevaluation("audio-track-initialized")
player.volume = effectivePlayerGain()
```

## Playback actions

```kotlin
fun playSong(song: Song, collection: List<Song>, sourceLabel: String? = song.album) {
    recordManualPlaybackStart()
    val startIndex = collection.indexOfFirst { it.id == song.id }.coerceAtLeast(0)
    setQueue(collection, startIndex, sourceLabel, shuffleEnabled, sourcePlaylistId)
}
```

For forks, keep playback actions in the manager or ViewModel wrappers. Do not control ExoPlayer directly from deep UI components.
