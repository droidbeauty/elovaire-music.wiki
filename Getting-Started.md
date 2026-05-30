## Device requirement

Elovaire requires Android 10 or later.

## Installing the app

Install an APK published through the repository release channel. The application also includes an update checker that can download a release APK and hand it to Android's package installer after installation permission is granted.

## First launch and permissions

Elovaire reads the device music library through Android `MediaStore`.

| Android version | Audio library permission |
| --- | --- |
| Android 13 and later | `READ_MEDIA_AUDIO` |
| Android 10 through Android 12L | `READ_EXTERNAL_STORAGE` |

Notification permission is declared for notification-capable Android versions so playback controls can be displayed when enabled.

## Library location

Elovaire scans the public Music directory and can use a selected preferred library folder. Music folder changes and MediaStore changes trigger refreshed library state.

## Starting playback

Select a song from a supported collection view. Playback exposes:

- Full now-playing screen
- Queue and progress controls
- Repeat and shuffle
- Playback notification with previous, next and shuffle actions
- Lyrics and equalizer entry points

## Supported file expectations

The library scanner recognizes a wider set of filename extensions than the player can guarantee to decode. Use [Playback Architecture](Playback-Architecture) for the playback support table and [Library and Metadata](Library-and-Metadata) for the scan allowlist.

## Source references

- [`app/src/main/AndroidManifest.xml`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/AndroidManifest.xml)
- [`LibraryRepository.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/library/LibraryRepository.kt)
- [`MediaStoreScanner.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/library/MediaStoreScanner.kt)
