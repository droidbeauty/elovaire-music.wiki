Elovaire's UI is built entirely with Jetpack Compose, but the current app structure is intentionally shell-heavy: one large root screen coordinates navigation, overlays, update banners, permission gating, and now-playing presentation.

## Main UI entry points

The current UI boot path is:

1. `MainActivity`
2. `ElovaireTheme`
3. `ElovaireRoot`

`MainActivity` is responsible for:

- edge-to-edge setup
- the cold-start splash experience
- theme transition overlay behavior
- notification deep-link handling into the player overlay

## Root screen structure

`ui/screens/ElovaireRoot.kt` is the main UI shell. It currently coordinates:

- runtime permission state
- library state collection
- playback state collection
- settings/preferences state
- navigation
- top-level chrome
- update banner visibility
- playlist dialogs
- changelog sheet
- full-screen now-playing overlay

This file is intentionally central, but it is also one of the most architecture-sensitive parts of the app.

## Top-level destinations

The current bottom-navigation destinations are:

- `home`
- `albums`
- `playlists`
- `search`

These are the only top-level tabs today.

## Detail and utility routes

The current navigation graph also includes:

- album detail
- playlist detail
- artist detail
- genre detail
- library collection detail
- settings
- equalizer
- changelog
- about

The app uses Navigation Compose for those screens.

## Important correction about the player screen

The code still defines a `PLAYER_ROUTE` constant, but the full now-playing experience is currently shown as an overlay outside the `NavHost`, not as a normal navigation destination.

That means player open/close behavior is driven by overlay state and transition snapshots rather than standard back-stack navigation.

## Home and browsing surfaces

The current UI experience includes:

- first-launch permission loading flow
- recently added albums
- recently played songs
- favorite/recommended albums derived from play history
- album, artist, and genre browsing
- playlist creation and management
- search with recent history

Favorites, playlists, play counts, and search history all come from `PreferenceStore`, not a database layer.

## Now-playing experience

The playback UI has two coordinated surfaces:

- a compact dock/mini-player
- a full-screen now-playing overlay

The full player currently includes:

- queue management
- lyrics presentation
- repeat and shuffle controls
- volume control
- favorite toggling
- fast album jump from the current track

Lyrics and queue are surfaced inside the player, so UI changes there should always be tested against active playback state.

## Visual system

The app's visual identity is currently built around:

- large artwork surfaces
- blurred/frosted chrome via Haze
- custom motion helpers in `ui/motion/ElovaireMotion.kt`
- shared top-bar chrome
- adaptive artwork-derived player tinting

`Artwork.kt` also keeps an in-memory cache for decoded artwork and gradients to avoid repeated heavy work during navigation and playback transitions.

## Settings and utility surfaces

The current settings flow exposes:

- theme mode
- text size preset
- bass boost
- spaciousness quick controls
- mono playback
- equalizer entry point
- manual library scan
- manual update check
- changelog access

The app also has:

- a dedicated changelog screen
- a changelog bottom sheet from the top-bar menu
- an about screen driven by `res/xml/info_screen`

## Update and permission UI

Two UI flows are easy to miss when documenting the app:

1. Update availability is shown as a banner over the main chrome.
2. Permission onboarding blocks the normal app shell until media permission is resolved.

Those are part of the current user experience and should be treated as first-class UI flows, not edge cases.

## Developer guidance

- Keep expensive work out of composables.
- Preserve shared playback state between mini-player and full player.
- Treat `ElovaireRoot.kt` changes as high-risk because they can affect navigation, overlays, and system UI all at once.
- Test both light and dark themes, missing artwork, long titles, and small screens after UI work.
