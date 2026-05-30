Elovaire is a native Android music player for offline libraries stored on the device. It uses Jetpack Compose for the interface, Android Media3 / ExoPlayer for playback, Android `MediaStore` for library access, and local preferences for user-facing settings and collections.

## Requirements

- Android 10 or later (`minSdk = 29`)
- Permission to read audio files on the device
- Internet access only for online lyrics lookup, changelog/release checks, and APK update downloads
- Optional USB audio hardware for supported direct-output routing scenarios

## Documentation

| Page | Contents |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, permissions, library folder selection and basic playback |
| [App Architecture](App-Architecture) | Application container, state ownership and major subsystems |
| [Library and Metadata](Library-and-Metadata) | MediaStore scanning, indexed extensions, metadata and local collections |
| [Playback Architecture](Playback-Architecture) | Media3 configuration, supported audio formats, queue and notifications |
| [Audio Processing and USB Output](Audio-Processing-and-USB-Output) | Equalizer, sound processing and USB direct-output eligibility |
| [Lyrics feature](Lyrics feature) | Local and online lyric resolution and caching |
| [Interface and Personalization](Interface-and-Personalization) | Navigation, themes, typography, search, favorites and playlists |
| [Updates and Permissions](Updates-and-Permissions) | App updater, foreground playback and permissions |
| [Development and Building](Development-and-Building) | Build stack and local build commands |

## Core capabilities

- Local music library browsing through Android `MediaStore`
- Albums, artists, genres, playlists, favorites, search history and recent-playback data
- Media3 playback with queue, repeat, shuffle, background notification controls and artwork
- Timed and plain lyric display with local resolution followed by online lookup
- In-app audio processing including equalizer, bass, treble, spaciousness, reverb and mono controls
- Android 13+ USB direct-output eligibility checking for compatible routes
- GitHub Releases based update checking and APK installation flow

## Source references

- [`README.md`](https://github.com/droidbeauty/elovaire-music/blob/main/README.md)
- [`app/build.gradle.kts`](https://github.com/droidbeauty/elovaire-music/blob/main/app/build.gradle.kts)
- [`AppContainer.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/core/AppContainer.kt)
