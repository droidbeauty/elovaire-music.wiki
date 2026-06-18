Elovaire’s visual identity depends on artwork, gradients, translucent surfaces, frosted effects, and animated player chrome. These features are GPU- and memory-sensitive.

## Rules

- Decode artwork close to display size.
- Cache artwork by stable identity.
- Avoid decoding the same image for player, mini-player, library and notification separately.
- Avoid palette/gradient extraction more than once per artwork key.
- Avoid refreshing blur snapshots every animation frame.
- Avoid applying blur to huge changing trees.
- Keep playback progress from invalidating artwork/backdrop surfaces.

## Notification artwork

Notification updates should avoid decoding large icons when only progress or play/pause changes. Decode only when the song/artwork identity changes.

## Blur and Haze

Use blur at stable boundaries. Avoid blur on large dynamic content, fast-scrolling lists, and route transitions unless profiling shows it is safe.

## Forking guidance

When adding visual polish, test fast scroll, player open/close, background playback, and memory after browsing many albums. Avoid full-resolution embedded artwork where thumbnails are sufficient, and keep caches bounded.
