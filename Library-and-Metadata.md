## Library source

Elovaire reads local audio through Android `MediaStore.Audio.Media` and includes items where `IS_MUSIC != 0`. The scanner uses the public Music directory, discovered secondary Music directories and a selected preferred library folder as allowed roots.

## Refresh model

`LibraryRepository` maintains `LibraryUiState` and:

- displays a cached library snapshot when one is available;
- checks a lightweight library signature for changes;
- enriches metadata after the initial library is available;
- observes MediaStore changes;
- watches the Music directory tree and schedules index refreshes when supported extensions change.

## Indexed filename extensions

The scanner schedules media indexing for these extensions:

| Group | Extensions |
| --- | --- |
| Platform-backed/common playback candidates | `mp3`, `m4a`, `aac`, `flac`, `wav`, `ogg`, `opus`, `amr`, `3gp`, `mp4`, `mka` |
| Indexed but not documented as guaranteed playback by this build | `aif`, `aiff`, `aifc`, `alac`, `wma`, `ape`, `dsf`, `dff` |

An indexed extension means that a file can enter the MediaStore-backed library. It does not guarantee that Android has a decoder for its contained audio sample format.

## Metadata and quality display

The scanner reads metadata using `MediaMetadataRetriever` and `MediaExtractor`. Available data includes:

- title, artist, album, year and genre;
- track and disc numbers;
- sample rate, bit depth and bitrate where Android exposes them;
- inferred display format and a user-facing quality string.

Lossless-format quality labels use `bitDepth/sampleRate` when metadata exists. Lossy-format quality labels use `bitrate/sampleRate` when metadata exists. Missing metadata produces a partial or absent quality label and does not define a playback limit.

## Display-format caveats

The format label is metadata presentation rather than codec validation:

- An `audio/ogg` MIME type is displayed as `OGG`, regardless of whether the contained sample codec is Vorbis, Opus or FLAC.
- Generic M4A metadata with a reported bit depth can be displayed as `ALAC` by the fallback format resolver. This does not guarantee ALAC decoding.

## Local collections and activity data

`PreferenceStore` persists:

- user-created playlists and favorite songs;
- search history;
- song and album play counts;
- recent song and album identifiers;
- collection view and sorting preferences;
- the selected library folder.

## Source references

- [`LibraryRepository.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/library/LibraryRepository.kt)
- [`MediaStoreScanner.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/library/MediaStoreScanner.kt)
- [`PreferenceStore.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/settings/PreferenceStore.kt)
