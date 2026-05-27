Elovaire uses Android Media3 / ExoPlayer for playback, but the current implementation adds several app-specific layers on top of the player engine: queue orchestration, progress/scrub state, notification handling, custom DSP, USB direct playback decisions, and USB DAC hardware volume support.

## Core playback stack

The main playback classes are:

- `PlaybackManager`
- `PlaybackNotificationController`
- `PlaybackKeepAliveService`
- `PlaybackProgressController`
- `PlaybackEffectsController`
- `EqualizerAudioProcessor`
- `BitPerfectUsbManager`
- `UsbDacHardwareVolumeManager`

`PlaybackManager` owns the long-lived player instance and exposes state through `StateFlow`.

## Media3 configuration

The app currently depends on:

- `media3-exoplayer`
- `media3-extractor`
- `media3-ui`
- `media3-session`

The player is built with:

- `DefaultMediaSourceFactory`
- `DefaultExtractorsFactory`
- `MediaSession`
- `setWakeMode(C.WAKE_MODE_LOCAL)`
- `setHandleAudioBecomingNoisy(true)`

The app prefers decoder fallback and enables custom audio processors through `ElovaireRenderersFactory`.

## Playback state model

`PlaybackUiState` currently carries:

- queue
- current index
- play/pause state
- repeat mode
- shuffle state
- source label
- volume
- audio session ID
- recent song IDs
- recent album IDs

Separate progress state comes from `PlaybackProgressController` so scrubbing can be managed without corrupting the core queue state.

## Queue and transport behavior

The current public playback operations include:

- `playSong(...)`
- `playAlbum(...)`
- `enqueueSong(...)`
- `playQueueIndex(...)`
- `togglePlayback()`
- `seekTo(...)`
- `skipNext()`
- `skipPrevious()`
- `toggleShuffle()`
- `cycleRepeatMode()`

When playback ends with repeat off and no next item, the queue is cleared.

## Audio focus and background behavior

Playback requests audio focus through `AudioFocusRequest`.

The manager also handles:

- focus gain/loss changes
- noisy route changes such as headphone unplug
- foreground/background notification behavior
- progress publishing while playing or paused

Notification playback is backed by `PlaybackNotificationController`, which uses `PlayerNotificationManager` and also exposes a custom shuffle action.

## MediaSession and notification integration

Playback is surfaced to the system through a single `MediaSession`.

This powers:

- system transport controls
- notification controls
- lock-screen and external media UI integration
- relaunch into `MainActivity` from playback surfaces

When the notification becomes active, `PlaybackKeepAliveService` is used to keep playback alive in the foreground.

## Custom DSP pipeline

Elovaire does not rely on the platform equalizer API for its main tone shaping. Instead it uses a custom in-app processor pipeline.

The current DSP model includes:

- 18 EQ bands
- bass control
- treble control
- spaciousness amount
- spaciousness mode selection
- mono downmix toggle

The 18 band center frequencies are:

```text
30, 60, 120, 250, 350, 500, 750, 1000, 1500, 2000, 3000, 4000, 5000, 6000, 8000, 10000, 12000, 16000 Hz
```

That means older documentation describing a 24-band EQ is no longer correct for the current app.

## Spaciousness modes

Current spaciousness modes are:

- `Off`
- `StereoWidth`
- `CrossfeedDepth`
- `EarlyReflectionRoom`
- `Philharmony`
- `HaasSpace`
- `HarmonicAir`

These are implemented inside the custom processor layer, not as simple UI presets only.

## USB direct playback and bit-perfect eligibility

`BitPerfectUsbManager` evaluates whether direct playback should be used on eligible USB output routes.

Current conditions include:

- Android 13+ only
- an eligible USB sink must be routed
- Bluetooth routes disable this path
- signal-altering effects must be inactive
- the active output format must be compatible with `AudioManager.getDirectPlaybackSupport(...)`

If those conditions hold, the player can be rebuilt without signal processing for direct playback.

## USB DAC hardware volume

The app also contains USB Audio Class hardware volume support through:

- `UsbAudioClassVolumeParser`
- `UsbDacHardwareVolumeManager`
- `UsbDacHardwareVolumeModels`

If a connected DAC exposes a writable feature-unit volume control, Elovaire can:

- detect the volume range
- read current hardware volume when possible
- write normalized hardware volume steps
- remember per-device hardware volume
- bypass software volume ownership for that route

This is a specialized feature and should always be validated on real hardware.

## Developer guidance

- Keep playback state centralized in `PlaybackManager`.
- Do not duplicate queue state in screens.
- If you touch DSP, retest USB direct playback eligibility because effects can disable that path.
- If you touch volume logic, retest normal speaker playback, Bluetooth output, and supported USB DACs.
- Validate notification, lock-screen, and background playback together after any state-machine changes.
