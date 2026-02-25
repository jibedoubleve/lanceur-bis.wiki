# Thumbnail System

Thumbnails are the icons displayed next to each alias in the search window and KeywordView.
They are loaded **asynchronously** after search results appear, so the UI is never blocked.

---

## Architecture

<!--placeholder: thumbnail-overview.plantuml-->
![thumbnail-overview](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/thumbnails/thumbnail-overview.plantuml)

Thumbnail files are stored in `%appdata%\probel\lanceur2\thumbnails\`.
Their filename is derived from `alias.FileName` with an `.ico` extension appended (e.g. `notepad.exe.ico`).
The SQLite `alias.thumbnail` column caches this computed path — it is checked first on load, but the path is always re-derivable from `FileName`.

---

## Loading Flow

<!--placeholder: thumbnail-flow.plantuml-->
![thumbnail-flow](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/thumbnails/thumbnail-flow.plantuml)

- Loading is **fire-and-forget**: `UpdateThumbnailAsync()` runs in the background.
- `QueryResult.Thumbnail` is observable; WPF binding updates the icon automatically when it changes.
- If a thumbnail file already exists on disk, retrieval is skipped entirely.

---

## Caching Strategy

<!--placeholder: thumbnail-caching.plantuml-->
![thumbnail-caching](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/thumbnails/thumbnail-caching.plantuml)

| Level | Location | Scope |
|-------|----------|-------|
| **Disk** | `%appdata%/thumbnails/` | Persistent across sessions |
| **Static Dictionary** | `Win32ThumbnailProvider._thumbnailCache` | Process lifetime — `BitmapSource` for Win32 apps |
| **Failure Set** | `FavIconDownloader._failedPaths` | Process lifetime — URLs that returned no favicon |

---

## Key Classes

<!--placeholder: thumbnail-classes.plantuml-->
![thumbnail-classes](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/thumbnails/thumbnail-classes.plantuml)

| Class | Role |
|-------|------|
| `ThumbnailService` | Central orchestrator; routes by alias type |
| `Win32ThumbnailProvider` | P/Invoke wrapper around `IShellItemImageFactory` |
| `Win32ThumbnailService` | Extracts and converts Win32 app icons |
| `PackagedAppSearchService` | Retrieves UWP app logos via Windows Package API |
| `FavIconService` / `FavIconDownloader` | Downloads favicons; tries DuckDuckGo, Google, then the site root |
| `QueryResult` | Observable base model exposing the `Thumbnail` property |