# Releases Version and Updates

Elovaire currently uses centralized version values plus a GitHub Releases-based update flow.

## Current version values

Version identity is centralized in `buildSrc/src/main/kotlin/AppBuildConfig.kt`:

```kotlin
object AppBuildConfig {
    const val packageName = "elovaire.music.app"
    const val versionCode = 1053
    const val versionName = "1.9.3"
}
```

`versionCode` controls Android upgrade ordering. `versionName` is the user-facing label.

## Release checklist

For a public release:

1. Increase `versionCode`.
2. Update `versionName`.
3. Update `app/src/main/res/xml/changelog.xml`.
4. Build and sign the release APK.
5. Test clean install and upgrade install.
6. Publish the APK to GitHub Releases.

## In-app changelog

The app reads changelog content from:

```text
app/src/main/res/xml/changelog.xml
```

The current parser is `ChangelogRepository`, and the UI shows the current app version's release entry first.

Keep the XML aligned with the shipped build, even if the GitHub release body contains additional detail.

## Update check behavior

`AppUpdateManager` checks GitHub Releases automatically during app startup and can also be triggered manually from Settings.

The manager currently:

- ignores draft releases
- ignores prereleases
- fetches from the GitHub Releases API, not just a hardcoded web page
- picks an APK asset from the release assets
- compares release versions against the installed `BuildConfig.VERSION_NAME`
- allows users to dismiss a specific available version

Dismissed-version state is stored in `PreferenceStore`.

## GitHub endpoints used

The current code checks:

- `https://api.github.com/repos/droidbeauty/elovaire-music/releases`
- `https://api.github.com/repos/droidbeauty/elovaire-music/releases/latest`

The list endpoint is tried first so the app can choose the highest newer non-draft, non-prerelease APK-bearing release.

## Asset selection behavior

The updater prefers APK assets whose names:

- end in `.apk`
- and contain either `release` or the application ID

If no such asset exists, it falls back to the first `.apk` asset in the release.

Because the app resolves assets through the API, a perfectly fixed asset filename is helpful but not strictly required for in-app update detection.

## Download and install flow

The current install flow is:

1. Download the selected APK into `cacheDir/updates`
2. Expose it through `FileProvider`
3. Launch `ACTION_VIEW` with APK MIME type
4. Grant read URI permission to the installer

Relevant manifest pieces:

```xml
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
```

and the `androidx.core.content.FileProvider` declaration backed by `@xml/file_paths`.

## Post-install behavior

After installation, `AppUpdateInstallReceiver` listens for:

```text
android.intent.action.MY_PACKAGE_REPLACED
```

It currently:

- deletes cached APK installers from `cacheDir/updates`
- relaunches `MainActivity`

## What to verify when touching updates

- no newer release available
- newer release available
- release body present or empty
- release with no APK asset
- interrupted download
- install prompt opens with a valid `content://` URI
- app relaunches cleanly after package replacement
- dismissed-version behavior resets when appropriate

## Direct download links

Direct "latest download" URLs only work if the asset filename remains stable across releases.

The safer public links are still:

- release page: `https://github.com/droidbeauty/elovaire-music/releases/latest`
- repository releases list: `https://github.com/droidbeauty/elovaire-music/releases`
