This page reflects the current repository workflow and the technical areas that are most important to verify before opening a pull request.

## Fork and clone

Fork the repository on GitHub, then clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/elovaire-music.git
cd elovaire-music
```

Add the original repository as `upstream`:

```bash
git remote add upstream https://github.com/droidbeauty/elovaire-music.git
git fetch upstream
```

## Keep your fork current

```bash
git checkout main
git pull upstream main
git push origin main
```

## Create a focused branch

Use a short descriptive branch name:

```bash
git checkout -b improve-search-animations
```

Examples:

- `fix-media-permission-refresh`
- `improve-equalizer-ux`
- `refactor-lyrics-cache`
- `debug-usb-direct-playback`
- `tighten-update-install-flow`

## Baseline before editing

Make sure the current repo builds before you change anything:

```bash
./gradlew assembleDebug
```

If you are touching logic-heavy code, also run unit tests:

```bash
./gradlew testDebugUnitTest
```

## Optional lyrics setup

If you are working on lyrics matching, you may want a local Genius token:

- Gradle property `GENIUS_ACCESS_TOKEN`
- environment variable `GENIUS_ACCESS_TOKEN`
- `local.properties`

The app builds without it, but Genius-based canonicalization will be skipped.

## High-risk change areas

These parts of the app deserve extra verification:

### Library and storage

- first launch with permission denied
- permission granted after denial
- manual library scan
- newly added music appearing after refresh
- deletion flow on scoped-storage Android versions

### Playback

- play/pause
- seek and scrub
- queue operations
- shuffle and repeat
- notification controls
- background playback
- lock-screen/external media controls

### DSP and USB audio

- EQ changes applied while playing
- spaciousness and mono toggles
- USB DAC routing
- bit-perfect direct playback eligibility on Android 13+
- hardware volume behavior on supported DACs

### Lyrics

- local embedded lyrics
- sidecar `.lrc` and `.txt`
- remote lookup fallback
- cache behavior after success, timeout, and not-found results

### Releases and updates

- version bump
- changelog entry
- release APK output naming
- update detection against GitHub Releases
- APK install flow via `FileProvider`

## Commit style

Keep commits short and specific.

Good examples:

- `Fix Android 13 media permission refresh`
- `Improve synced lyrics fallback scoring`
- `Refine equalizer spacing and labels`
- `Handle USB DAC direct playback rebuild safely`

Avoid vague messages like:

- `changes`
- `fix stuff`
- `update files`

## Pull request expectations

A good PR should explain:

- what changed
- why it changed
- how it was tested
- screenshots or recordings for UI changes
- device details for playback or USB-specific fixes

Example:

```md
## Summary

Improves lyrics fallback when only sidecar files are present and no remote match is available.

## Testing

- Built with `./gradlew assembleDebug`
- Ran `./gradlew testDebugUnitTest`
- Tested local `.lrc` and `.txt` lyrics on device
- Confirmed queue/player UI still updates correctly
```
