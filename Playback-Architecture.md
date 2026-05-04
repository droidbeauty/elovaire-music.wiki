Elovaire uses Android Media3 / ExoPlayer as the foundation for playback.

This page explains the main playback concepts a developer should keep in mind before changing queue behavior, notification controls, playback state, equalizer integration, or the now-playing UI.

## Main technologies

The app declares dependencies on:

- `media3-exoplayer`
- `media3-extractor`
- `media3-ui`
- `media3-session`

These libraries provide the core player engine, media extraction support, optional UI helpers, and Android media-session integration.

## Playback responsibilities

A music player usually needs to coordinate several pieces of state:

- current track
- play/pause state
- playback position
- duration
- queue
- repeat mode
- shuffle mode
- audio focus
- notification controls
- media-session state
- route/output behavior
- user preferences such as EQ/spaciousness settings

When changing playback behavior, make sure the UI, notification, and Media3 player state remain consistent.

## MediaSession integration

The README describes notification playback controls and media-session integration.

Media-session integration is important because it allows Android and other surfaces to understand the app as a media player. It can affect:

- notification transport controls
- lock-screen playback controls
- headset button behavior
- Bluetooth controls
- assistant/media resumption behavior
- external system UI controls

Playback changes should be tested with:

- app foreground
- app background
- notification controls
- lock screen
- Bluetooth/headset controls, if available

## Queue behavior

The now-playing screen includes queue support. A clean queue implementation should define how these actions behave:

- play item immediately
- add to queue
- remove from queue
- skip next/previous
- shuffle queue
- repeat one/repeat all
- restore queue after process death, if supported
- handle deleted/unavailable tracks

Avoid letting multiple screens maintain independent copies of queue state.

## Audio focus and auto pause

The README mentions an auto-pause feature so playback does not disrupt other apps that might play other media.

When working on this area, consider these cases:

- another media app starts playback
- a phone call arrives
- Bluetooth device disconnects
- headphones are unplugged
- another app temporarily ducks audio
- the user manually resumes playback

Audio focus behavior should feel respectful and predictable.

## Equalizer and audio effects

The README mentions a built-in 24-band EQ and spaciousness presets.

When changing sound processing:

- keep settings persistent
- avoid applying effects twice
- make sure playback continues safely when effects are unavailable
- test on different Android versions and devices
- assume device/vendor audio stacks may behave differently
- avoid crashing if an audio effect cannot be initialized

## Playback testing checklist

Before merging playback changes, test:

- play/pause
- seek
- next/previous
- queue changes
- repeat and shuffle
- background playback
- notification controls
- lock-screen controls
- audio focus interruption
- large local files
- files with unusual metadata
- app restart during or after playback
- update/install flow if playback is active

## Developer principle

Playback code should be treated as stateful infrastructure. Keep it predictable, centralized, and easy to reason about. Small UI changes should not accidentally create new player instances or reset playback state.
