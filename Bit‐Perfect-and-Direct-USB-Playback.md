Elovaire includes a direct-output-oriented USB path. It is best understood as Android direct playback through Media3/AudioTrack when supported by the OS, route, decoded format, and current audio settings. It is not a custom USB Audio Class streaming engine and should not be described as a universal guarantee across every device and DAC.

## Main classes

```text
PlaybackManager
BitPerfectUsbManager
UsbDacHardwareVolumeManager
PlaybackEffectsController
ElovaireRenderersFactory
```

`PlaybackManager` can create the player with or without signal processors:

```kotlin
ElovaireRenderersFactory(
    appContext,
    if (enableSignalProcessing) audioProcessorsProvider() else emptyArray(),
)
```

## Effects and direct playback

`AppContainer` wires EQ/effect settings into direct-output reevaluation:

```kotlin
preferenceStore.eqSettings.collect { settings ->
    playbackEffectsController.updateSettings(settings)
    playbackManager.reevaluateAudioOutputPath()
}
```

If a new DSP feature changes audio samples, it should either make direct playback ineligible or be bypassed only in an explicit clean/direct path.

## Audio track config

Direct-output eligibility should be based on decoded PCM output, not file extension:

```kotlin
override fun onAudioTrackInitialized(..., audioTrackConfig: AudioSink.AudioTrackConfig) {
    bitPerfectUsbManager.updateCurrentAudioTrackConfig(audioTrackConfig)
    scheduleAudioPathReevaluation("audio-track-initialized")
}
```

## Forking checklist

- Keep Bluetooth ineligible for bit-perfect USB semantics.
- Rebuild ExoPlayer only when the effective audio path changes.
- Preserve queue/index/position/repeat/shuffle when a rebuild is required.
- Keep player gain at unity in direct mode.
- Disable software fade/crossfade/replay-gain/loudness paths in direct mode.
- Test USB connect/disconnect while playing and paused.
- Avoid claims that exceed Android direct playback guarantees.
