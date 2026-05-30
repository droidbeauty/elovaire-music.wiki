## Media3 configuration

Elovaire uses **AndroidX Media3 / ExoPlayer 1.10.1** with `media3-exoplayer`, `media3-extractor`, `media3-ui` and `media3-session`. The application requires Android 10 or later (`minSdk = 29`).

The player is assembled through `PlaybackManager` and `ElovaireRenderersFactory`:

```kotlin
private val extractorsFactory = DefaultExtractorsFactory()
    .setConstantBitrateSeekingEnabled(true)

ElovaireRenderersFactory(appContext, audioProcessors)
    .setEnableAudioFloatOutput(false)
    .setEnableDecoderFallback(true)
    .setExtensionRendererMode(DefaultRenderersFactory.EXTENSION_RENDERER_MODE_PREFER)
```

`ElovaireRenderersFactory` builds `DefaultAudioSink` with the app's audio processor array. The Gradle configuration includes no optional Media3 audio decoder extension. ExoPlayer uses Android platform decoders for sample decoding unless the platform provides additional device support.

## Container extraction and decoding

Media3 identifies container support separately from audio sample decoding. The app can index containers such as `.m4a`, `.mp4` and `.mka`, but the contained codec determines whether playback is documented.

## Documented playback support on Android 10+

For lossy formats, the table lists bitrate or sampling-frequency information published by Android. For lossless and PCM formats, it lists documented bit depths and sampling frequencies.

| Format / codec | Indexed extensions or containers | Playback status | Documented Android baseline | Qualification |
| --- | --- | --- | --- | --- |
| **MP3** | `.mp3`; indexed MPEG-4 or Matroska-family files containing MP3 | Supported | Mono/stereo; **8–320 kbps** CBR or VBR | Android 10+ documents MP3 in MPEG-4 and Matroska; applicable MP3 seeking uses constant-bitrate seeking. |
| **AAC-LC** | `.aac`, `.m4a`, `.mp4`, `.3gp` | Supported | Standard sampling frequencies **8–48 kHz**; mono/stereo/5.0/5.1 | ADTS AAC is supported; Android does not publish a universal AAC bitrate ceiling in its baseline table. |
| **HE-AAC v1 / v2** | AAC in an indexed supported container | Supported | Standard sampling frequencies **8–48 kHz** | Android platform decoder path is within the app's API 29+ baseline. |
| **xHE-AAC** | Typically `.m4a` or `.mp4` | Supported | Standard sampling frequencies **8–48 kHz**, up to 8 channels | Android supports xHE-AAC decoding from Android 9; all supported Elovaire devices meet that version requirement. |
| **AAC-ELD** | AAC in an indexed supported container | Supported by platform decoder | Standard sampling frequencies **16–48 kHz**, mono/stereo | Low-delay AAC profile rather than a typical library format. |
| **FLAC** | `.flac`; indexed MPEG-4, Matroska-family or Ogg content containing FLAC | Supported | Mono/stereo; up to **48 kHz**; **16-bit recommended**; **24-bit decoded without dithering** | Media3 supports Ogg containing FLAC and uses the platform FLAC decoder with its built-in extractor; no universal 96/192/384 kHz guarantee is declared. |
| **PCM / WAVE** | `.wav` | Supported | **8-bit and 16-bit linear PCM**; rates up to hardware limits | Float output is not enabled by the app's Media3 configuration. |
| **Vorbis** | `.ogg`; indexed MPEG-4 or Matroska-family content containing Vorbis | Supported | Platform decoder/container support documented; no universal published bitrate or sample-rate ceiling | Android 10+ documents MPEG-4/M4A Vorbis. |
| **Opus** | `.ogg`, Ogg-wrapped `.opus`; indexed MPEG-4 or Matroska-family content containing Opus | Supported | Platform decoder/container support documented; no universal published bitrate or sample-rate ceiling | The scanner does not include `.webm`, even though Android documents WebM as an Opus container. |
| **AMR-NB** | `.amr`, `.3gp` | Supported | **4.75–12.2 kbps at 8 kHz** | Supported for local playback but uncommon for music libraries. |
| **AMR-WB** | `.amr`, `.3gp` | Supported | **6.60–23.85 kbps at 16 kHz** | Supported for local playback but uncommon for music libraries. |

## Indexed formats without a guaranteed decoder path

| Indexed format / extension | Status | Documentation basis |
| --- | --- | --- |
| **ALAC / Apple Lossless** (`.alac`, or ALAC in `.m4a`) | Indexed; not guaranteed playable | Android's baseline format table does not list ALAC. Media3 documents ALAC through its optional FFmpeg decoder, and that extension is not declared in the app dependencies. |
| **AIFF / AIF / AIFC** (`.aif`, `.aiff`, `.aifc`) | Indexed; not guaranteed playable | The extensions are in the scan allowlist; neither the referenced Media3 progressive-container table nor Android baseline table provides the app with a documented guaranteed path. |
| **WMA** (`.wma`) | Indexed; not guaranteed playable | No WMA decoder module or app-specific decoder is present in the inspected configuration. |
| **APE / Monkey's Audio** (`.ape`) | Indexed; not guaranteed playable | No APE decoder module or app-specific decoder is present in the inspected configuration. |
| **DSD / DSF / DFF** (`.dsf`, `.dff`) | Indexed; not guaranteed playable | No native DSD or DoP decoding/output implementation is present in the inspected playback configuration. |
| **MKA** (`.mka`) | Indexed container; codec-dependent | Matroska is a container. A supported contained audio codec is required for documented playback. |
| **M4A / MP4** (`.m4a`, `.mp4`) | Indexed container; codec-dependent | MPEG-4 is a container. Supported cases include documented AAC-family, FLAC, MP3, Vorbis and Opus paths; ALAC is not a guaranteed case. |

## Queue, focus and session behavior

`PlaybackManager` owns the ExoPlayer instance and publishes queue, current item, play state, repeat mode, shuffle state, progress and volume state. It requests media audio focus and handles audio-device changes. A Media3 `MediaSession` is constructed for playback integration.

## Playback notification

`PlaybackNotificationController` uses `PlayerNotificationManager`, provides title, artist and artwork, exposes previous, next and shuffle controls, and starts a foreground playback service while a notification-backed playback item is active. A paused notification is hidden after 180 seconds when it has not already been dismissed.

## Seeking

The app enables `DefaultExtractorsFactory.setConstantBitrateSeekingEnabled(true)`. Media3 documents this mechanism for applicable MP3, ADTS AAC and AMR streams that require approximate constant-bitrate seeking.

## Reference documentation

- [Media3 ExoPlayer supported formats](https://developer.android.com/media/media3/exoplayer/supported-formats)
- [Android supported media formats](https://developer.android.com/media/platform/supported-formats)

## Source references

- [`gradle/libs.versions.toml`](https://github.com/droidbeauty/elovaire-music/blob/main/gradle/libs.versions.toml)
- [`app/build.gradle.kts`](https://github.com/droidbeauty/elovaire-music/blob/main/app/build.gradle.kts)
- [`PlaybackManager.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackManager.kt)
- [`ElovaireRenderersFactory.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/ElovaireRenderersFactory.kt)
- [`PlaybackNotificationController.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackNotificationController.kt)
- [`MediaStoreScanner.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/library/MediaStoreScanner.kt)
