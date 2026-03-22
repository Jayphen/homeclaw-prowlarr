---
name: prowlarr
description: >-
  Search for torrents and trigger downloads via Prowlarr, and request movies/TV
  shows via Overseerr. Use when someone asks to find, search, download, or grab
  a movie, TV show, book, game, or torrent. Also use when someone wants to
  request a movie or TV show be added to the media library.
allowed-domains:
  - ${PROWLARR_HOST}
  - ${OVERSEERR_HOST}
metadata:
  requires:
    env:
      - PROWLARR_HOST
      - PROWLARR_URL
      - PROWLARR_API_KEY
---

# Prowlarr & Overseerr

Search indexers via Prowlarr and send results to download clients. Optionally
request movies/TV via Overseerr.

## Setup

The skill needs these env vars in `.env`:

```
PROWLARR_HOST=prowlarr.example.com
PROWLARR_URL=https://prowlarr.example.com
PROWLARR_API_KEY=your-api-key

# Optional — only needed for movie/TV requests
OVERSEERR_HOST=overseerr.example.com
OVERSEERR_URL=https://overseerr.example.com
OVERSEERR_API_KEY=your-api-key
```

The `_HOST` vars are used for domain allowlisting. The `_URL` vars are used
in API calls. `OVERSEERR_*` vars are optional -- only needed for request
functionality.

## Prowlarr: Searching

Use `prowlarr__http_call` to search:

```
prowlarr__http_call(
  url="${PROWLARR_URL}/api/v1/search?query=QUERY&type=search&limit=20&offset=0&categories=CATS",
  headers={"X-Api-Key": "${PROWLARR_API_KEY}"}
)
```

### Category IDs

| Type   | Category ID |
|--------|-------------|
| TV     | 5000        |
| Movies | 2000        |
| Books  | 7000        |
| Games  | 4050        |

For a general search, omit the `categories` parameter.

When the user says "find me X" or "search for X", infer the category from
context. If unclear, ask. Always URL-encode the query.

### Presenting results

Show the top 5-8 results in a readable format:

```
1. Release.Title.Here
   Seeds: 42 | Size: 4.2 GB | Indexer: 1337x | Uploaded: 2026-03-15

2. Another.Release.Name
   Seeds: 18 | Size: 2.1 GB | Indexer: Nyaa | Uploaded: 2026-03-10
```

Sort by seeders (highest first) -- the API already does this, but verify.
Always show seeders, size (in GB), indexer name, and upload date.

### Filtering results

Apply common-sense filtering:
- For **games**: prefer PC releases unless the user specifies a platform.
  Filter out console-specific releases (PS4, Xbox, Switch) unless requested.
- For **books**: prefer EPUB/PDF over audiobook unless the user asks for audio.
- Remove obviously unrelated results (wrong language, cam rips for movies, etc.)

The user can also use `+term` to require and `-term` to exclude in their query.
Pass these to the API as part of the query string, then also filter results
client-side for accuracy.

## Prowlarr: Grabbing (downloading)

When the user picks a result, grab it with:

```
prowlarr__http_call(
  method="POST",
  url="${PROWLARR_URL}/api/v1/search",
  headers={"X-Api-Key": "${PROWLARR_API_KEY}", "Content-Type": "application/json"},
  body={"guid": "RELEASE_GUID", "indexerId": INDEXER_ID}
)
```

The `guid` and `indexerId` come from the search result.

**IMPORTANT**: Always confirm with the user before grabbing. Show them the
exact release name, size, and seeders, and ask "Should I send this to your
download client?" before calling the grab endpoint.

## Overseerr: Requesting media

If Overseerr is configured, you can search and request movies/TV shows.

### Search

```
prowlarr__http_call(
  url="${OVERSEERR_URL}/api/v1/search?query=QUERY",
  headers={"X-Api-Key": "${OVERSEERR_API_KEY}"}
)
```

Returns results with `mediaType` ("movie" or "tv"), `title`/`name`, and
`releaseDate`/`firstAirDate`. Show results with year for disambiguation.

### Request

After the user confirms which item to request:

```
prowlarr__http_call(
  method="POST",
  url="${OVERSEERR_URL}/api/v1/request",
  headers={"X-Api-Key": "${OVERSEERR_API_KEY}", "Content-Type": "application/json"},
  body={"mediaType": "movie", "mediaId": ID}
)
```

Use the `id` and `mediaType` from the search result.

## Conversation patterns

- "Find the latest episode of Severance" -> search TV category, present results
- "Download that second one" -> grab the second result from the previous search
- "Can you get me the Dune audiobook?" -> search books, filter for audiobook
- "Request Dune Part Two" -> Overseerr search for movie, then request
- "Search for Baldur's Gate 3" -> search games category, prefer PC releases

## Error handling

- If Prowlarr returns no results, suggest broadening the query or trying
  different terms.
- If a grab fails, tell the user and suggest trying a different release.
- If the API is unreachable, suggest checking the Prowlarr URL and API key
  in the skill settings.
