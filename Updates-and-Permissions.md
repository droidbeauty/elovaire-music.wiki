## Permissions and optional features

| Permission or feature declaration | Purpose in the app |
| --- | --- |
| `READ_MEDIA_AUDIO` | Reads audio media on Android versions using the media-specific permission model. |
| `READ_EXTERNAL_STORAGE` with `maxSdkVersion="32"` | Reads local music on Android versions through Android 12L. |
| `INTERNET` | Online lyrics lookup and GitHub Releases update operations. |
| `MODIFY_AUDIO_SETTINGS` | Audio playback/output configuration. |
| `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Keeps active playback notification/service behavior available. |
| `POST_NOTIFICATIONS` | Allows playback notification controls on applicable Android versions. |
| `REQUEST_INSTALL_PACKAGES` | Supports installation of downloaded APK updates through Android's package installer flow. |
| Optional `android.hardware.usb.host` | Allows compatible USB audio routing scenarios without making USB hardware mandatory. |

## Release update flow

`AppUpdateManager` checks GitHub Releases, ignores draft and prerelease entries, chooses an APK asset, compares semantic version components, and presents an available stable release when it is newer than the installed version and not dismissed.

When the user starts an update, the app:

1. downloads the APK to its update directory;
2. reports download progress when content length is available;
3. exposes the APK through `FileProvider`;
4. launches the Android package installer with read access to the file.

Downloaded APK installers are cleared as part of update-manager initialization.

## Background playback notification

A foreground media playback service is declared in the manifest. `PlaybackNotificationController` displays Media3 notification controls for active queue playback and keeps the service active with the notification when needed.

## Source references

- [`app/src/main/AndroidManifest.xml`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/AndroidManifest.xml)
- [`AppUpdateManager.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/update/AppUpdateManager.kt)
- [`PlaybackNotificationController.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/playback/PlaybackNotificationController.kt)
