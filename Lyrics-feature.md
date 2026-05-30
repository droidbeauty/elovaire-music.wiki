## Resolution order

`LyricsRepository` resolves lyrics for a song in this order:

1. Cached result, when allowed by the lookup mode.
2. Local lyric resolution.
3. Online resolution when an internet-capable network is available.

Local results are preferred and may provide synchronized or plain lyrics.

## Online providers

The online lookup pipeline uses:

- Genius metadata lookup to improve canonical artist/title query variants when configured;
- LRCLIB candidate search and lyric retrieval;
- lyrics.ovh candidate search and lyric retrieval.

Candidate selection prioritizes synchronized lyrics and confidence scoring.

## Caching and requests

The lyrics subsystem:

- caches positive, not-found and timeout outcomes with time-to-live behavior;
- de-duplicates in-flight requests using a normalized lookup key;
- prefetches lyrics where appropriate;
- cancels obsolete in-flight requests when songs are no longer relevant.

## Offline behavior

Without an internet-capable active network, online lookup is skipped and the repository returns a cached/negative outcome after local resolution does not produce lyrics.

## Source references

- [`LyricsRepository.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/lyrics/LyricsRepository.kt)
- [`LyricsService.kt`](https://github.com/droidbeauty/elovaire-music/blob/main/app/src/main/java/com/elovaire/music/data/lyrics/LyricsService.kt)
