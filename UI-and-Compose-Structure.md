Elovaire uses Jetpack Compose for its Android UI.

The UI is intended to feel polished, artwork-led, and calm while still providing quick access to library browsing and playback controls.

## Main UI technologies

The app declares dependencies on:

- Compose UI
- Compose UI Graphics
- Compose Foundation
- Compose Animation
- Compose Material 3
- Compose UI tooling and previews
- Navigation Compose
- Lifecycle Runtime Compose
- Haze

## UI design direction

Elovaire’s interface is built around:

- album and artwork presentation
- compact playback controls
- a full now-playing experience
- lyrics and queue surfaces
- light/dark theme support
- smooth Android-native motion
- visually consistent, minimal screens

## Compose development guidance

When adding or changing composables:

- keep composables small and focused
- pass immutable UI state where possible
- pass events upward instead of directly mutating global state
- keep heavy work outside composables
- avoid loading large artwork directly on the main thread
- preview reusable UI pieces when practical
- test both light and dark theme behavior

## Navigation

The app uses Navigation Compose.

When adding screens, define:

- the route
- required arguments
- optional arguments
- how the screen is reached
- whether it appears in primary navigation
- back behavior
- whether it should preserve playback controls

Music apps often have many entry points into the same screen, such as album details from search, artist view, queue, playlist, or now playing. Keep route definitions consistent to avoid duplicated screen logic.

## Artwork-led surfaces

Artwork is central to the visual identity of Elovaire.

When dealing with artwork:

- treat artwork as optional
- provide graceful fallback visuals
- avoid blocking UI while artwork loads
- avoid unnecessary recomposition caused by bitmap-heavy state
- consider memory usage with large libraries
- verify contrast in both light and dark themes

## Haze and visual effects

The project uses Haze for frosted/blur-style UI layers.

Blur and transparency can make the app feel refined, but they should be used carefully:

- avoid making text hard to read
- test on lower-end devices
- keep important controls clear
- avoid excessive nested blur effects
- verify performance during scrolling and playback

## Now-playing surfaces

Elovaire includes both a compact now-playing bar and a full now-playing screen.

Developer considerations:

- both surfaces should reflect the same playback state
- actions should be consistent between compact and expanded controls
- queue and lyrics overlays should not desync from the active track
- playback controls should remain responsive during transitions
- background artwork effects should not compromise readability

## Theme behavior

The README describes built-in light and dark theme support.

When changing theme code:

- check light mode
- check dark mode
- check system-following behavior, if supported
- verify text contrast
- verify icon contrast
- verify album-art fallback colors
- verify notification and system bar appearance

## UI testing checklist

Before merging UI changes, test:

- first launch
- empty library state
- large library state
- missing artwork
- long song titles
- long album names
- long artist names
- portrait layout on small and large phones
- light and dark theme
- now-playing transition
- queue and lyrics overlays
- playback controls while scrolling
