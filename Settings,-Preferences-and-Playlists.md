`PreferenceStore` is the central persistence layer for settings, user playlists, favorites, search history, play counts, recent playback, update dismissal state, and selected library folder.

## Preference flow pattern

```kotlin
private val _themeMode = MutableStateFlow(loadThemeMode())
val themeMode: StateFlow<ThemeMode> = _themeMode.asStateFlow()

private val _eqSettings = MutableStateFlow(loadEqSettings())
val eqSettings: StateFlow<EqSettings> = _eqSettings.asStateFlow()
```

Setters update both storage and memory state:

```kotlin
fun setThemeMode(themeMode: ThemeMode) {
    preferences.edit {
        putString(KEY_THEME_MODE, themeMode.name)
    }
    _themeMode.value = themeMode
}
```

## Search history

```kotlin
fun addSearchHistoryEntry(entry: SearchHistoryEntry) {
    val updated = buildList {
        add(entry)
        _searchHistory.value.asSequence()
            .filter { it.key != entry.key }
            .take(MAX_SEARCH_HISTORY - 1)
            .forEach(::add)
    }
    preferences.edit {
        putString(KEY_SEARCH_HISTORY, updated.joinToString(RECORD_SEPARATOR) { it.serialize() })
    }
    _searchHistory.value = updated
}
```

## Playlists

```kotlin
fun createPlaylist(name: String): Long {
    val trimmedName = name.trim()
    if (trimmedName.isBlank()) return -1L
    val playlist = Playlist(id = System.currentTimeMillis(), name = trimmedName)
    persistPlaylists(listOf(playlist) + _userPlaylists.value)
    return playlist.id
}
```

Adding songs keeps IDs distinct:

```kotlin
playlist.copy(songIds = (playlist.songIds + songIds).distinct())
```

## Forking guidance

When adding settings, add load/persist helpers, expose read-only flows, keep keys stable, preserve migrations, avoid storing large objects in SharedPreferences, and persist IDs rather than UI labels.
