# Thumbnail System

Thumbnails are the icons displayed next to each alias in the search window and KeywordView.
They are loaded **asynchronously** after search results appear, so the UI is never blocked.

---

## Architecture

![thumbnail-classes](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/arch_thumbnails.plantuml)

`ThumbnailService` orchestrates a chain of `IThumbnailStrategy` implementations registered in the DI container.
The strategies are tried in order; each one checks its own applicability and returns early if the alias already has a thumbnail on disk.

| Order | Strategy                       | Target                                 |
|-------|--------------------------------|----------------------------------------|
| 1     | `FavIconAppThumbnailStrategy`  | URL aliases — downloads the favicon    |
| 2     | `Win32AppThumbnailStrategy`    | Win32 executables and directories      |
| 3     | `PackagedAppThumbnailStrategy` | Packaged (UWP / MSIX) applications     |

Thumbnail files are stored in `%appdata%\probel\lanceur2\thumbnails\`.
Their filename is derived from the **XxHash64** hash of `alias.FileName` (e.g. `a3f5c8d1e2b4f6a7.png`).
The SQLite `alias.thumbnail` column caches this computed path — it is checked first on load.

---

## Loading Flow

![thumbnail-flow](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/thumbnails.plantuml)

- Loading is **fire-and-forget**: `UpdateThumbnail()` starts a background task and returns immediately.
- `QueryResult.Thumbnail` is observable; WPF binding updates the icon automatically when it changes.
- Once a thumbnail is found, it is persisted to the database via `IAliasManagementService.UpdateThumbnail()`.
- If a thumbnail file already exists on disk, retrieval is skipped entirely.

---

## Key Classes

| Class | Role |
|-------|------|
| `ThumbnailService` | Orchestrator — iterates over `IThumbnailStrategy` implementations |
| `FavIconAppThumbnailStrategy` | Downloads favicon for URL aliases via `FavIconService` |
| `Win32AppThumbnailStrategy` | Extracts icon/thumbnail for Win32 executables and directories |
| `PackagedAppThumbnailStrategy` | Retrieves logo for UWP / MSIX applications |
| `Win32ThumbnailProvider` | P/Invoke wrapper around `IShellItemImageFactory` |
| `Win32ThumbnailService` | Extracts and converts Win32 app icons to `ImageSource` |
| `PackagedAppSearchService` | Retrieves UWP app logos via Windows Package API |
| `FavIconService` / `FavIconDownloader` | Downloads favicons; tries DuckDuckGo, Google, then the site root |
| `QueryResult` | Observable base model exposing the `Thumbnail` property |
