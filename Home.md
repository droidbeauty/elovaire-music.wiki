<!-- obsidian --><p>Welcome to the Elovaire developer wiki!</p>
<p>Elovaire is a native Android music player focused on offline local-library playback, polished album-first browsing, artwork-led UI surfaces, and a calm listening experience.</p>
<p>This wiki is intended for developers who want to understand how the project is structured, how to build it locally, and where to look before changing playback, library scanning, UI, releases, or update behavior.</p>
<h2 data-heading="Suggested reading order">Suggested reading order</h2>
<ol>
<li><a href="Project-Architecture" data-href="Project-Architecture" class="internal-link">Project Architecture</a></li>
<li><a href="Build-and-Development-Setup" data-href="Build-and-Development-Setup" class="internal-link">Build and Development Setup</a></li>
<li><a href="Media-Library-and-Storage" data-href="Media-Library-and-Storage" class="internal-link">Media Library and Storage</a></li>
<li><a href="Playback-Architecture" data-href="Playback-Architecture" class="internal-link">Playback Architecture</a></li>
<li><a href="UI-and-Compose-Structure" data-href="UI-and-Compose-Structure" class="internal-link">UI and Compose Structure</a></li>
<li><a href="Releases-Versioning-and-Updates" data-href="Releases-Versioning-and-Updates" class="internal-link">Releases Versioning and Updates</a></li>
<li><a href="Contributing-and-Forking" data-href="Contributing-and-Forking" class="internal-link">Contributing and Forking</a></li>
</ol>
<h2 data-heading="Project at a glance">Project at a glance</h2>
<p>Elovaire is built as a single-module Android application using Kotlin, Jetpack Compose, Android Media3 / ExoPlayer, Android <code>MediaStore</code>, Android Storage Access Framework, Material 3, and Gradle Kotlin DSL.</p>
<p>The app is designed around a few core ideas:</p>
<ul>
<li>local music playback first</li>
<li>clean navigation through albums, artists, playlists, and now-playing surfaces</li>
<li>Android-native media scanning and playback behavior</li>
<li>a Compose-based UI with visually polished artwork-driven screens</li>
<li>GitHub Releases as the public distribution/update source</li>
</ul>
<h2 data-heading="Main repository areas">Main repository areas</h2>

Area | Purpose
-- | --
app/ | Main Android application module
app/src/main/ | Android app source, manifest, resources, and XML config
buildSrc/ | Shared build constants such as package name and version values
gradle/libs.versions.toml | Version catalog for Gradle plugins and dependencies
renders/ | README and promotional visual assets
README.md | Public-facing project overview


<h2 data-heading="Development expectations">Development expectations</h2>
<p>When working on Elovaire, test changes with real local audio files where possible. Playback, metadata, storage permissions, and library scanning can vary across Android versions and device vendors, so emulator-only testing may miss important behavior.</p>Welcome to the Elovaire developer wiki!

Elovaire is a native Android music player focused on offline local-library playback, polished album-first browsing, artwork-led UI surfaces, and a calm listening experience.

This wiki is intended for developers who want to understand how the project is structured, how to build it locally, and where to look before changing playback, library scanning, UI, releases, or update behavior.

## Suggested reading order

1. [[Project Architecture](https://github.com/droidbeauty/elovaire-music/wiki/Home/Project-Architecture)](Project-Architecture)
2. [[Build and Development Setup](https://github.com/droidbeauty/elovaire-music/wiki/Home/Build-and-Development-Setup)](Build-and-Development-Setup)
3. [[Media Library and Storage](https://github.com/droidbeauty/elovaire-music/wiki/Home/Media-Library-and-Storage)](Media-Library-and-Storage)
4. [[Playback Architecture](https://github.com/droidbeauty/elovaire-music/wiki/Home/Playback-Architecture)](Playback-Architecture)
5. [[UI and Compose Structure](https://github.com/droidbeauty/elovaire-music/wiki/Home/UI-and-Compose-Structure)](UI-and-Compose-Structure)
6. [[Releases Versioning and Updates](https://github.com/droidbeauty/elovaire-music/wiki/Home/Releases-Versioning-and-Updates)](Releases-Versioning-and-Updates)
7. [[Contributing and Forking](https://github.com/droidbeauty/elovaire-music/wiki/Home/Contributing-and-Forking)](Contributing-and-Forking)

## Project at a glance

Elovaire is built as a single-module Android application using Kotlin, Jetpack Compose, Android Media3 / ExoPlayer, Android `MediaStore`, Android Storage Access Framework, Material 3, and Gradle Kotlin DSL.

The app is designed around a few core ideas:

- local music playback first
- clean navigation through albums, artists, playlists, and now-playing surfaces
- Android-native media scanning and playback behavior
- a Compose-based UI with visually polished artwork-driven screens
- GitHub Releases as the public distribution/update source

## Main repository areas

| Area | Purpose |
| --- | --- |
| `app/` | Main Android application module |
| `app/src/main/` | Android app source, manifest, resources, and XML config |
| `buildSrc/` | Shared build constants such as package name and version values |
| `gradle/libs.versions.toml` | Version catalog for Gradle plugins and dependencies |
| `renders/` | README and promotional visual assets |
| `README.md` | Public-facing project overview |

## Development expectations

When working on Elovaire, test changes with real local audio files where possible. Playback, metadata, storage permissions, and library scanning can vary across Android versions and device vendors, so emulator-only testing may miss important behavior.