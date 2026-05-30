## Navigation destinations

The Compose UI defines these destinations:

| Destination | Purpose |
| --- | --- |
| Home | Main discovery and recent-listening entry point |
| Albums | Album collection browsing |
| Playlists | User collection and favorites access |
| Search | Local library search and history |
| Player | Full now-playing experience |
| Equalizer | Audio-processing controls |
| Settings | App preferences |
| Changelog | Release notes presentation |
| About | Application information |
| Album, genre and artist | Collection detail browsing |
| Library collection | Song-oriented collection view |

## Presentation

`MainActivity` provides:

- edge-to-edge window rendering;
- a cold-start splash on first application creation;
- theme transitions;
- text size integration through preferences;
- navigation into the player when opened from a playback notification.

## Stored preferences and collections

`PreferenceStore` persists:

- theme mode and text size preset;
- grid/list and sort choices for collection pages;
- selected library folder;
- equalizer and processing settings;
- playback volume;
- search history;
- favorites and user-created playlists;
- play counts and recent song/album IDs;
- dismissed update version.

## Source references

- [`MainActivity.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/MainActivity.kt)
- [`ElovaireRoot.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/ui/screens/ElovaireRoot.kt)
- [`PreferenceStore.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/settings/PreferenceStore.kt)
