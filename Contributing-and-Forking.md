This page is for developers who want to fork Elovaire, experiment with changes, or prepare contributions.

## Fork the repository

On GitHub, open the repository page and choose **Fork**.

Then clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/elovaire-music.git
cd elovaire-music
```

Add the original repository as `upstream`:

```bash
git remote add upstream https://github.com/droidbeauty/elovaire-music.git
git fetch upstream
```

## Keep your fork up to date

```bash
git checkout main
git pull upstream main
git push origin main
```

## Create a feature branch

Use a short branch name that describes the change:

```bash
git checkout -b improve-now-playing-queue
```

Examples:

```text
fix-media-permission-flow
improve-album-grid
update-media3
add-library-empty-state
refactor-update-checker
```

## Build before changing code

Make sure the project builds before you start:

```bash
./gradlew assembleDebug
```

This helps separate existing setup issues from issues introduced by your own changes.

## Development workflow

A simple workflow:

1. Create a branch.
2. Make a focused change.
3. Build locally.
4. Test on a device when possible.
5. Commit with a clear message.
6. Push the branch to your fork.
7. Open a pull request.

## Commit message style

Keep commit messages short but descriptive.

Good examples:

```text
Fix media permission request on Android 13
Improve album artwork fallback rendering
Update release artifact naming
Refactor queue state handling
```

Avoid vague messages such as:

```text
changes
fix
stuff
update files
```

## What to test

For UI changes:

- light theme
- dark theme
- long titles
- missing artwork
- small screens
- now-playing controls

For playback changes:

- play/pause
- next/previous
- queue
- background playback
- notification controls
- audio focus interruptions

For library changes:

- fresh install
- permission denied
- permission granted
- large local library
- files with missing metadata
- Android 13+ media permissions
- Android 12L and older storage permissions

For release/update changes:

- version values
- APK build output
- install from file
- upgrade from previous version
- GitHub release metadata handling

## Code style guidance

General project style:

- prefer Kotlin idioms
- keep UI declarative and state-driven
- avoid blocking the main thread
- keep playback state centralized
- avoid duplicating media-library logic across screens
- handle missing metadata and artwork gracefully
- keep release/version changes centralized

## Signing and secrets

Never commit:

- keystore files
- signing passwords
- local Gradle properties containing secrets
- API tokens
- generated private release credentials

Use local configuration or CI secrets for release signing.

## Pull request notes

A helpful pull request should explain:

- what changed
- why it changed
- how it was tested
- screenshots or screen recordings for UI changes
- any known limitations

Example:

```md
## Summary

Improves the album detail screen spacing and fallback artwork behavior.

## Testing

- Built with `./gradlew assembleDebug`
- Tested light and dark theme
- Tested albums with and without embedded artwork
```
