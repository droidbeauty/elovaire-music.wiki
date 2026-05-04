Elovaire uses centralized version values and GitHub Releases-based distribution/update behavior.

This page explains what to update before a release and what to consider when changing update-related code.

## Version values

The app version values are centralized in:

```text
buildSrc/src/main/kotlin/AppBuildConfig.kt
```

The current structure is:

```kotlin
object AppBuildConfig {
    const val packageName = "elovaire.music.app"

    // Internal build number used by Android for upgrades.
    const val versionCode = 1025

    // User-facing version shown in the app.
    const val versionName = "1.7"
}
```

Android uses `versionCode` to determine whether one installed APK can upgrade another. The user sees `versionName`.

## Release rule

For every public release:

1. Increase `versionCode`.
2. Update `versionName`.
3. Update changelog XML if the release notes are shown inside the app.
4. Build the release artifact.
5. Test install/upgrade behavior.
6. Publish the APK through GitHub Releases.

## Changelog

The README notes that changelog entries are defined in:

```text
app/src/main/res/xml/changelog.xml
```

Keep this file aligned with GitHub release notes when possible.

Good changelog entries are short and user-focused:

- Added …
- Improved …
- Fixed …
- Changed …
- Removed …

## Release artifact naming

The Gradle build script copies generated APK and AAB files to predictable names based on the package name and build type.

Examples:

```text
elovaire.music.app-debug.apk
elovaire.music.app-release.apk
elovaire.music.app-release.aab
```

This behavior is implemented in the `androidComponents` block in `app/build.gradle.kts`.

## GitHub Releases update flow

The README describes an OTA update flow based on automatic GitHub release checks.

When working on update behavior, consider:

- network failure
- no release available
- malformed release metadata
- release exists but has no APK asset
- APK download fails
- user cancels installation
- Android blocks install from unknown sources
- app updates successfully and receives package replacement event

## Install permissions and FileProvider

The manifest declares:

```xml
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
```

and configures an `androidx.core.content.FileProvider`.

The update flow should use content URIs provided through `FileProvider` rather than unsafe raw `file://` paths.

## Package replacement receiver

The manifest declares:

```xml
<receiver
    android:name=".data.update.AppUpdateInstallReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
    </intent-filter>
</receiver>
```

This receiver can be used to react after the app package has been replaced by an update.

## Direct latest APK links

A GitHub URL like this only works if the release asset filename is stable:

```text
https://github.com/droidbeauty/elovaire-music/releases/latest/download/elovaire.music.app-release.apk
```

If the asset filename changes between releases, use the safer latest release page instead:

```text
https://github.com/droidbeauty/elovaire-music/releases/latest
```

For README buttons, the release page link is safer unless release assets always use the same filename.

## Release checklist

Before publishing:

- `versionCode` increased
- `versionName` updated
- changelog updated
- release APK built
- release APK installed on a clean device
- upgrade tested from previous release
- playback works after upgrade
- library permission still works after upgrade
- update checker recognizes the new release
- GitHub release notes written
- APK asset uploaded
