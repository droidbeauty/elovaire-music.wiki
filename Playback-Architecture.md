<!-- obsidian --><p>Elovaire playback is built on <strong>AndroidX Media3 / ExoPlayer 1.10.0</strong> using <code>media3-exoplayer</code>, <code>media3-extractor</code>, <code>media3-ui</code>, and <code>media3-session</code>. The player uses a custom <code>ElovaireRenderersFactory</code> backed by <code>DefaultAudioSink</code>, enables decoder fallback, prefers installed extension renderers, and enables constant-bitrate seeking for formats such as MP3 and ADTS AAC.</p>
<pre><code class="language-kotlin">private val extractorsFactory = DefaultExtractorsFactory()
    .setConstantBitrateSeekingEnabled(true)

private fun createPlayer(enableSignalProcessing: Boolean): ExoPlayer {
    return ExoPlayer.Builder(appContext)
        .setRenderersFactory(
            ElovaireRenderersFactory(
                appContext,
                if (enableSignalProcessing) audioProcessorsProvider() else emptyArray(),
            )
                .setEnableAudioFloatOutput(false)
                .setEnableDecoderFallback(true)
                .setExtensionRendererMode(DefaultRenderersFactory.EXTENSION_RENDERER_MODE_PREFER),
        )
        .setMediaSourceFactory(DefaultMediaSourceFactory(appContext, extractorsFactory))
        .setAudioAttributes(playbackAudioAttributes, false)
        .setWakeMode(C.WAKE_MODE_LOCAL)
        .setHandleAudioBecomingNoisy(true)
        .build()
}
</code></pre>
<h3 data-heading="Supported local playback formats">Supported local playback formats</h3>
<p>The table below describes support in the <strong>current application build</strong>. Elovaire declares <code>minSdk = 27</code> (Android 8.1), and it does <strong>not</strong> bundle Media3 software decoder extensions such as FFmpeg, FLAC, or Opus extensions. Consequently, extraction/container support comes from Media3 while actual audio decoding and high-resolution limits are determined by Android platform decoders and the connected output device.</p>
<p>For lossy codecs, the table reports bitrate and/or decoded sample-rate support where Android publishes a guarantee. For lossless or uncompressed audio, it reports PCM bit depth and sample-rate limits where documented.</p>

Format / common file type | Current build support | Documented baseline capability for Elovaire-supported Android devices | Notes
-- | -- | -- | --
MP3 (.mp3) | Supported | 8–320 kbps, CBR or VBR, mono/stereo. Android does not publish a guaranteed MP3 sample-rate range in its platform table. | Media3 plays MP3 directly; Elovaire enables constant-bitrate seeking for streams that otherwise have limited seeking.
AAC-LC / HE-AAC (.m4a, .mp4, .aac ADTS) | Supported | Standard decoded sample rates 8–48 kHz; mono, stereo, 5.0 and 5.1 content. Android does not publish a general AAC bitrate ceiling in its platform table. | AAC-LC, HE-AACv1 and HE-AACv2 are available across the app's supported API range. ADTS AAC benefits from constant-bitrate seeking.
xHE-AAC (.m4a, .mp4) | Conditionally supported | Standard decoded sample rates 8–48 kHz, up to 8 channels. | Android platform decoder support begins at Android 9 / API 28; it is not guaranteed on Elovaire's minimum Android 8.1 / API 27 device.
AAC-ELD | Supported by platform decoder | Decoded sample rates 16–48 kHz, mono/stereo. | Mainly a low-delay AAC profile rather than a typical offline music-library format.
FLAC (.flac; FLAC in Ogg/Matroska when recognized) | Supported | Mono/stereo, sample rates up to 48 kHz; 16-bit recommended and 24-bit decoded without dithering according to Android platform documentation. | The current build uses Media3's extractor plus the Android FLAC decoder; it does not bundle a software FLAC extension. 32-bit/384 kHz is not an app-level guaranteed capability. Higher-resolution success is device/route dependent.
WAV / linear PCM (.wav) | Supported | Guaranteed platform baseline: 8-bit and 16-bit linear PCM; playback sample rate is limited by hardware/output route. | Media3 plays WAV directly. The app disables Media3 32-bit float output, so no float-output high-resolution guarantee is advertised.
Ogg Vorbis (.ogg) | Supported | Android provides a platform Vorbis decoder; no guaranteed bitrate or sample-rate ceiling is stated in the Android platform table. | Media3 supports Ogg containers containing Vorbis.
Opus (.ogg, .webm; container-dependent) | Supported with container caveats | Android decoder support is available from Android 5.0+, therefore within Elovaire's API 27+ range; Android does not publish bitrate/sample-rate limits in its platform table. | Media3 supports Ogg/WebM containers with Opus. Opus in MP4 is an Android 10+ platform/container case and must not be treated as guaranteed on API 27–28.
AMR-NB (.amr, .3gp) | Technically supported | 4.75–12.2 kbps at 8 kHz. | Supported by Media3/Android but not a typical music-library format.
AMR-WB (.amr, .3gp) | Technically supported | 6.60–23.85 kbps at 16 kHz. | Supported by Media3/Android but not a typical music-library format.


<h3 data-heading="High-resolution and bit-perfect playback note">High-resolution and bit-perfect playback note</h3>
<p>Elovaire contains USB-DAC and bit-perfect routing logic, but the existence of a direct/bit-perfect path does not itself increase the set of codecs or resolution combinations that the Android decoder and output route can accept. The app should therefore document <strong>verified device/USB-DAC combinations</strong> separately from its guaranteed format support. In particular, a claim such as <strong>FLAC 32-bit/384 kHz</strong> requires device-and-route testing and should not be presented as universal support for the current build.</p>
<h3 data-heading="Implementation notes">Implementation notes</h3>
<ul>
<li><code>DefaultExtractorsFactory.setConstantBitrateSeekingEnabled(true)</code> improves approximate seeking for applicable constant-bitrate MP3 and ADTS AAC files.</li>
<li><code>DefaultRenderersFactory.EXTENSION_RENDERER_MODE_PREFER</code> prefers optional extension decoders only when they are included in the app package; none of Media3's optional audio decoder extensions are declared by the current Gradle dependencies.</li>
<li><code>setEnableAudioFloatOutput(false)</code> keeps the <code>DefaultAudioSink</code> on integer rather than explicitly enabling the 32-bit float output path for high-resolution integer PCM or float PCM input.</li>
</ul>
<h3 data-heading="Sources">Sources</h3>
<ul>
<li>Application configuration: <a href="https://github.com/droidbeauty/elovaire-music/blob/main/app/build.gradle.kts" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/droidbeauty/elovaire-music/blob/main/app/build.gradle.kts" data-tooltip-position="top"><code>app/build.gradle.kts</code></a>, <a href="https://github.com/droidbeauty/elovaire-music/blob/main/gradle/libs.versions.toml" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/droidbeauty/elovaire-music/blob/main/gradle/libs.versions.toml" data-tooltip-position="top"><code>gradle/libs.versions.toml</code></a>, <a href="https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackManager.kt" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackManager.kt" data-tooltip-position="top"><code>PlaybackManager.kt</code></a>, and <a href="https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/ElovaireRenderersFactory.kt" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/ElovaireRenderersFactory.kt" data-tooltip-position="top"><code>ElovaireRenderersFactory.kt</code></a>.</li>
<li>Android Developers: <a href="https://developer.android.com/media/media3/exoplayer/supported-formats" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://developer.android.com/media/media3/exoplayer/supported-formats" data-tooltip-position="top">Media3 ExoPlayer supported formats</a>.</li>
<li>Android Developers: <a href="https://developer.android.com/media/platform/supported-formats" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://developer.android.com/media/platform/supported-formats" data-tooltip-position="top">Android platform supported media formats</a>.</li>
<li>Android Developers: <a href="https://developer.android.com/reference/androidx/media3/exoplayer/audio/DefaultAudioSink.Builder#setEnableFloatOutput(boolean)" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://developer.android.com/reference/androidx/media3/exoplayer/audio/DefaultAudioSink.Builder#setEnableFloatOutput(boolean)" data-tooltip-position="top"><code>DefaultAudioSink.Builder.setEnableFloatOutput</code></a>.</li>
</ul>Elovaire playback is built on **AndroidX Media3 / ExoPlayer 1.10.0** using `media3-exoplayer`, `media3-extractor`, `media3-ui`, and `media3-session`. The player uses a custom `ElovaireRenderersFactory` backed by `DefaultAudioSink`, enables decoder fallback, prefers installed extension renderers, and enables constant-bitrate seeking for formats such as MP3 and ADTS AAC.

```kotlin
private val extractorsFactory = DefaultExtractorsFactory()
    .setConstantBitrateSeekingEnabled(true)

private fun createPlayer(enableSignalProcessing: Boolean): ExoPlayer {
    return ExoPlayer.Builder(appContext)
        .setRenderersFactory(
            ElovaireRenderersFactory(
                appContext,
                if (enableSignalProcessing) audioProcessorsProvider() else emptyArray(),
            )
                .setEnableAudioFloatOutput(false)
                .setEnableDecoderFallback(true)
                .setExtensionRendererMode(DefaultRenderersFactory.EXTENSION_RENDERER_MODE_PREFER),
        )
        .setMediaSourceFactory(DefaultMediaSourceFactory(appContext, extractorsFactory))
        .setAudioAttributes(playbackAudioAttributes, false)
        .setWakeMode(C.WAKE_MODE_LOCAL)
        .setHandleAudioBecomingNoisy(true)
        .build()
}
```

### Supported local playback formats

The table below describes support in the **current application build**. Elovaire declares `minSdk = 27` (Android 8.1), and it does **not** bundle Media3 software decoder extensions such as FFmpeg, FLAC, or Opus extensions. Consequently, extraction/container support comes from Media3 while actual audio decoding and high-resolution limits are determined by Android platform decoders and the connected output device.

For lossy codecs, the table reports bitrate and/or decoded sample-rate support where Android publishes a guarantee. For lossless or uncompressed audio, it reports PCM bit depth and sample-rate limits where documented.

| Format / common file type | Current build support | Documented baseline capability for Elovaire-supported Android devices | Notes |
| --- | --- | --- | --- |
| **MP3** (`.mp3`) | **Supported** | **8–320 kbps**, CBR or VBR, mono/stereo. Android does not publish a guaranteed MP3 sample-rate range in its platform table. | Media3 plays MP3 directly; Elovaire enables constant-bitrate seeking for streams that otherwise have limited seeking. |
| **AAC-LC / HE-AAC** (`.m4a`, `.mp4`, `.aac` ADTS) | **Supported** | Standard decoded sample rates **8–48 kHz**; mono, stereo, 5.0 and 5.1 content. Android does not publish a general AAC bitrate ceiling in its platform table. | AAC-LC, HE-AACv1 and HE-AACv2 are available across the app's supported API range. ADTS AAC benefits from constant-bitrate seeking. |
| **xHE-AAC** (`.m4a`, `.mp4`) | **Conditionally supported** | Standard decoded sample rates **8–48 kHz**, up to 8 channels. | Android platform decoder support begins at **Android 9 / API 28**; it is not guaranteed on Elovaire's minimum Android 8.1 / API 27 device. |
| **AAC-ELD** | **Supported by platform decoder** | Decoded sample rates **16–48 kHz**, mono/stereo. | Mainly a low-delay AAC profile rather than a typical offline music-library format. |
| **FLAC** (`.flac`; FLAC in Ogg/Matroska when recognized) | **Supported** | Mono/stereo, sample rates up to **48 kHz**; **16-bit recommended** and **24-bit decoded without dithering** according to Android platform documentation. | The current build uses Media3's extractor plus the Android FLAC decoder; it does not bundle a software FLAC extension. **32-bit/384 kHz is not an app-level guaranteed capability.** Higher-resolution success is device/route dependent. |
| **WAV / linear PCM** (`.wav`) | **Supported** | Guaranteed platform baseline: **8-bit and 16-bit linear PCM**; playback sample rate is limited by hardware/output route. | Media3 plays WAV directly. The app disables Media3 32-bit float output, so no float-output high-resolution guarantee is advertised. |
| **Ogg Vorbis** (`.ogg`) | **Supported** | Android provides a platform Vorbis decoder; no guaranteed bitrate or sample-rate ceiling is stated in the Android platform table. | Media3 supports Ogg containers containing Vorbis. |
| **Opus** (`.ogg`, `.webm`; container-dependent) | **Supported with container caveats** | Android decoder support is available from Android 5.0+, therefore within Elovaire's API 27+ range; Android does not publish bitrate/sample-rate limits in its platform table. | Media3 supports Ogg/WebM containers with Opus. Opus in MP4 is an Android 10+ platform/container case and must not be treated as guaranteed on API 27–28. |
| **AMR-NB** (`.amr`, `.3gp`) | **Technically supported** | **4.75–12.2 kbps at 8 kHz**. | Supported by Media3/Android but not a typical music-library format. |
| **AMR-WB** (`.amr`, `.3gp`) | **Technically supported** | **6.60–23.85 kbps at 16 kHz**. | Supported by Media3/Android but not a typical music-library format. |

### Formats not guaranteed by the current build

| Format | Status | Reason |
| --- | --- | --- |
| **ALAC / Apple Lossless** (`.m4a`) | **Not guaranteed** | Media3 can decode ALAC through its optional FFmpeg extension, but this application does not declare or bundle that extension, and Android's baseline audio-support table does not list ALAC as a guaranteed platform codec. |
| **32-bit / 96–384 kHz FLAC or WAV** | **Device-dependent; not guaranteed** | The current build relies on Android platform decoders/output routing and explicitly disables Media3 float output. No code or dependency in the app establishes a universal high-resolution capability. |
| **DSD, WavPack, APE/Monkey's Audio, Musepack** | **Not declared / not guaranteed** | No corresponding bundled decoder extension or app-specific decoder implementation is present in the current dependency set. |

### High-resolution and bit-perfect playback note

Elovaire contains USB-DAC and bit-perfect routing logic, but the existence of a direct/bit-perfect path does not itself increase the set of codecs or resolution combinations that the Android decoder and output route can accept. The app should therefore document **verified device/USB-DAC combinations** separately from its guaranteed format support. In particular, a claim such as **FLAC 32-bit/384 kHz** requires device-and-route testing and should not be presented as universal support for the current build.

### Implementation notes

- `DefaultExtractorsFactory.setConstantBitrateSeekingEnabled(true)` improves approximate seeking for applicable constant-bitrate MP3 and ADTS AAC files.
- `DefaultRenderersFactory.EXTENSION_RENDERER_MODE_PREFER` prefers optional extension decoders only when they are included in the app package; none of Media3's optional audio decoder extensions are declared by the current Gradle dependencies.
- `setEnableAudioFloatOutput(false)` keeps the `DefaultAudioSink` on integer rather than explicitly enabling the 32-bit float output path for high-resolution integer PCM or float PCM input.

### Sources

- Application configuration: [`[app/build.gradle.kts](https://github.com/droidbeauty/elovaire-music/blob/main/app/build.gradle.kts)`](https://github.com/droidbeauty/elovaire-music/blob/main/app/build.gradle.kts), [`[gradle/libs.versions.toml](https://github.com/droidbeauty/elovaire-music/blob/main/gradle/libs.versions.toml)`](https://github.com/droidbeauty/elovaire-music/blob/main/gradle/libs.versions.toml), [`[PlaybackManager.kt](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackManager.kt)`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackManager.kt), and [`[ElovaireRenderersFactory.kt](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/ElovaireRenderersFactory.kt)`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/ElovaireRenderersFactory.kt).
- Android Developers: [[Media3 ExoPlayer supported formats](https://developer.android.com/media/media3/exoplayer/supported-formats)](https://developer.android.com/media/media3/exoplayer/supported-formats).
- Android Developers: [[Android platform supported media formats](https://developer.android.com/media/platform/supported-formats)](https://developer.android.com/media/platform/supported-formats).
- Android Developers: [`[DefaultAudioSink.Builder.setEnableFloatOutput](https://developer.android.com/reference/androidx/media3/exoplayer/audio/DefaultAudioSink.Builder#setEnableFloatOutput(boolean))`](https://developer.android.com/reference/androidx/media3/exoplayer/audio/DefaultAudioSink.Builder#setEnableFloatOutput(boolean)).