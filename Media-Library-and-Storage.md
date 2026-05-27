Elovaire is an offline-first player. The current library implementation is based on Android `MediaStore`, with additional metadata enrichment from file-level readers and a cached local snapshot for faster startup.

## Source of truth

The current library source of truth is `MediaStore.Audio.Media`, filtered by:

```text
IS_MUSIC != 0
```

The app is not built around a cloud account or streaming catalog.

## Runtime permissions

The manifest currently declares:

```xml
<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
<uses-permission
    android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="32" />
```

That maps to:

| Android version | Permission used |
| --- | --- |
| Android 13+ | `READ_MEDIA_AUDIO` |
| Android 12L and lower | `READ_EXTERNAL_STORAGE` |

The first-launch UI requests audio permission before the main experience is shown.

## Library scan roots

`MediaStoreScanner` does more than a plain `MediaStore` query. It also builds an allowed-root list from:

- the public `Music/` directory
- discovered secondary storage `Music/` directories
- an optional preferred folder path if one is set in preferences

Only indexed files under those roots are kept in the in-app library.

## Important correction about folder picking

The codebase contains helper code and stored preference fields for a preferred library folder path, but the current UI does not expose an active folder picker flow. The present app behavior is still effectively `MediaStore`-driven, not a user-facing SAF-only folder browser.

Do not document Storage Access Framework folder selection as a finished user feature unless that UI flow is wired back in.

## Metadata enrichment

After the `MediaStore` query, the scanner enriches tracks with file-level metadata using:

- `MediaMetadataRetriever`
- `MediaExtractor`

The enriched fields include:

- title
- artist
- album
- release year
- genre
- track number
- disc number
- audio format
- audio quality text such as bitrate or bit-depth/sample-rate

The scanner also strips common explicit markers from display titles while preserving an explicit flag on the song model.

## Supported audio extensions

The current scan/index refresh logic recognizes these extensions:

- `mp3`
- `m4a`
- `aac`
- `flac`
- `wav`
- `aif`
- `aiff`
- `aifc`
- `alac`
- `ogg`
- `opus`
- `wma`
- `ape`
- `dsf`
- `dff`
- `amr`
- `3gp`
- `mp4`
- `mka`

Support in `MediaStore` visibility, metadata extraction, and playback still depends on device codec support.

## Snapshot caching

Library state is cached to:

```text
filesDir/library_snapshot_v3.json
```

On launch, `LibraryRepository` will:

1. load the cached snapshot if available
2. show cached songs/albums immediately
3. compare a lightweight library signature against current indexed media
4. trigger a refresh only when the index or metadata needs updating

This is why app startup can populate quickly even before a full rescan finishes.

## Auto-refresh behavior

Library refreshes are triggered by:

- a `ContentObserver` on `MediaStore.Audio.Media.EXTERNAL_CONTENT_URI`
- a recursive `FileObserver` rooted in the current `Music/` directory
- manual scan requests from Settings

Manual scan forces a media index refresh and metadata enrichment.

## Album construction and sorting

Albums are assembled from scanned songs by `albumId`.

Within an album:

- songs are sorted by disc number, then track number when track tags exist
- otherwise they fall back to filename order

The full song list is exposed newest-first by `dateAddedSeconds`.

## Deletion flow

Song deletion is routed through `ContentResolver.delete(song.uri, ...)`.

If direct deletion fails because of scoped-storage restrictions, the app falls back to:

- `MediaStore.createDeleteRequest(...)` on Android 11+
- `RecoverableSecurityException` handling on Android 10

After deletion succeeds, the app removes playlist/favorite references and refreshes the library.

## Developer guidance

- Prefer content URIs over filesystem assumptions.
- Treat metadata as incomplete and vendor-dependent.
- Keep scanning work off the main thread.
- Test with large libraries, multi-disc albums, missing tags, missing artwork, and non-English metadata.
- If you change scan roots or path filtering, verify both the initial snapshot load and refresh behavior.
