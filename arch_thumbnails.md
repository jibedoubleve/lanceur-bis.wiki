# Thumbnail System

Thumbnails are the icons displayed next to each alias in the search window and KeywordView.
They are loaded **asynchronously** after search results appear, so the UI is never blocked.

---

## Architecture

> [!TIP]
> To render the diagrams of this page, install the *PlantUML for GitHub* browser extension (see [Home](Home)).

```plantuml
@startuml
title: Thumbnail System — Components

interface IThumbnailService {
    + UpdateThumbnail(queryResult: QueryResult)
}

interface IThumbnailStrategy {
    + UpdateThumbnailAsync(alias: AliasQueryResult): Task
}

class ThumbnailService {
    - _thumbnailStrategy: IEnumerable<IThumbnailStrategy>
    --
    + UpdateThumbnail(queryResult: QueryResult)
    - CanReturnEarly(queryResult): bool
}

class FavIconAppThumbnailStrategy {
    + UpdateThumbnailAsync(alias: AliasQueryResult): Task
}

class Win32AppThumbnailStrategy {
    + UpdateThumbnailAsync(alias: AliasQueryResult): Task
}

class PackagedAppThumbnailStrategy {
    + UpdateThumbnailAsync(alias: AliasQueryResult): Task
}

class Win32ThumbnailService <<internal>> {
    + GetThumbnail(path: string): ImageSource?
}

class Win32ThumbnailProvider <<internal, static>> {
    + GetThumbnail(fileName, width, height, options): BitmapSource
}

IThumbnailService <|.. ThumbnailService
IThumbnailStrategy <|.. FavIconAppThumbnailStrategy
IThumbnailStrategy <|.. Win32AppThumbnailStrategy
IThumbnailStrategy <|.. PackagedAppThumbnailStrategy
ThumbnailService o-- IThumbnailStrategy : iterates in order
Win32AppThumbnailStrategy --> Win32ThumbnailService : uses
Win32ThumbnailService --> Win32ThumbnailProvider : calls

@enduml
```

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

```plantuml
@startuml
title: Thumbnail management

participant ViewModel                    as vm
participant ThumbnailService             as ts
participant FavIconAppThumbnailStrategy  as fias
participant Win32AppThumbnailStrategy    as w32as
participant PackagedAppThumbnailStrategy as paas
participant Win32ThumbnailService        as wts
participant Win32ThumbnailProvider       as wtp
participant FavIconService               as fis
participant FavIconDownloader            as fid
participant PackagedAppSearchService     as pas
participant AliasManagementService       as ams
participant WWW                          as web

note right vm
    UpdateThumbnail is called by the ViewModel
    when a search result is displayed (lazy loading).
end note

vm -> ts++: UpdateThumbnail(queryResult)

alt #LightPink Early exit
    note right ts
        Returns immediately if any of the following:
        - IsThumbnailDisabled is true
        - queryResult is not an AliasQueryResult
        - Thumbnail file already exists on disk
        - FileName is null or empty
    end note
    vm <-- ts: return
end

' === Strategy 1: FavIconAppThumbnailStrategy ===
ts -> fias++: UpdateThumbnailAsync(alias)
alt #LightPink Thumbnail already exists on disk
    ts <-- fias: return
end
fias -> fis++: UpdateFaviconAsync
fis -> fid++: RetrieveAndSaveFavicon
fid -> web++: GET favicon
fid <-- web--
fid -> fid: SaveToFile
fis <-- fid--
fias <-- fis--
fias -> ams: UpdateThumbnail(alias)
ts <-- fias--

' === Strategy 2: Win32AppThumbnailStrategy ===
ts -> w32as++: UpdateThumbnailAsync(alias)
alt #LightPink Thumbnail already exists on disk
    ts <-- w32as: return
end
w32as -> wts++: GetThumbnail
wts -> wtp++: GetThumbnail
wts <-- wtp--
w32as <-- wts--
w32as -> w32as: CopyToImageRepository
w32as -> ams: UpdateThumbnail(alias)
ts <-- w32as--

' === Strategy 3: PackagedAppThumbnailStrategy ===
ts -> paas++: UpdateThumbnailAsync(alias)
alt #LightPink Thumbnail already exists on disk\nor not a packaged application
    ts <-- paas: return
end
paas -> pas++: GetByInstalledDirectoryAsync
paas <-- pas--
paas -> paas: CopyToImageRepository
paas -> ams: UpdateThumbnail(alias)
ts <-- paas--

vm <-- ts--

note right ams
    Persists the thumbnail path to the database.
    QueryResult.Thumbnail raises INotifyPropertyChanged —
    the UI reflects the update automatically.
end note

@enduml
```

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
