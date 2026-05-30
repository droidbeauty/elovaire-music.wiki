## In-app processing

`PlaybackEffectsController` supplies one `EqualizerAudioProcessor` to Media3 through the app's custom audio sink. Audio settings are persisted by `PreferenceStore` and applied through the container.

The processing model includes:

- equalizer band values;
- bass and treble controls;
- spaciousness amount and spaciousness mode;
- reverb duration and profile;
- mono playback.

An effect is considered signal-altering when mono is enabled, an equalizer/bass/treble value is non-zero, reverb duration is active, or enabled spaciousness has a non-zero value.

## Direct-output eligibility

`BitPerfectUsbManager` checks whether Android can use a direct playback path for the decoded output configuration.

| Requirement | Behavior |
| --- | --- |
| Android version | Direct-output eligibility is evaluated on Android 13 / API 33 and later. |
| Output route | An active USB device, USB headset or USB accessory sink is required. |
| Bluetooth | A Bluetooth output route prevents USB direct-output eligibility. |
| Effects | Signal-altering app effects prevent direct-output eligibility. |
| Validation | The app calls `AudioManager.getDirectPlaybackSupport(...)` for the active decoded `AudioTrack` configuration. |

## PCM encodings considered by the route check

The route eligibility mapping recognizes:

- 8-bit PCM;
- 16-bit PCM;
- 24-bit packed PCM;
- 32-bit integer PCM;
- floating-point PCM.

This list describes formats that the route checker can evaluate after playback has produced a corresponding decoded output format. It does not declare that all source codecs or all sampling frequencies are decodable on every device.

## High-resolution wording

The app can state:

- Android-documented FLAC support through 24-bit / 48 kHz under the published baseline;
- runtime eligibility for direct PCM output through a compatible Android 13+ USB route.

The app does not declare a fixed maximum high-resolution sampling frequency and does not provide a general guarantee for 96 kHz, 192 kHz or 384 kHz playback.

## Source references

- [`PlaybackEffectsController.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackEffectsController.kt)
- [`BitPerfectUsbManager.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/BitPerfectUsbManager.kt)
- [`PlaybackManager.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackManager.kt)
- [`PreferenceStore.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/settings/PreferenceStore.kt)
