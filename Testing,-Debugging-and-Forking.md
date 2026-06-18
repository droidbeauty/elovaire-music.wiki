## Build checks

```bash
./gradlew assembleDebug
./gradlew lint
./gradlew test
```

Run release build if changing Gradle, resources, package names, FileProvider, update install flow, or minification settings.

## Playback checks

Test start playback from song/album/search, pause/resume, seek, next/previous, shuffle/repeat, queue changes, mini-player, full player, notification controls, background playback, audio focus, Bluetooth, wired headset, speaker, and USB if supported.

## Library checks

Test first permission grant, cached snapshot load, manual refresh, file added/removed, metadata change, preferred folder change, large library scan, no-permission state, albums, and songs.

## Lyrics checks

Test local `.lrc`, embedded synced lyrics, embedded plain lyrics, LRCLIB remote result, Genius fallback with token, no-token fallback, lyrics.ovh plain fallback, cached results, rapid track switching, and visibility gating.

## UI/motion checks

Test top-level navigation, album detail open/back, playlist detail open/back, player open/close, search typing/open result, settings/EQ, dialogs/sheets, lyrics overlay, fast scrolling, animation scale 1x, 0.5x, and disabled animations.

## Forking checklist

1. Change package/application ID carefully.
2. Check FileProvider authorities.
3. Check update release URL/owner/repo.
4. Check notification launch intent.
5. Test permissions on a real device.
6. Test playback on real local files.
7. Test USB/Bluetooth only on real devices.
