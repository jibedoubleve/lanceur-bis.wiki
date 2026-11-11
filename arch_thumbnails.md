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
    + Priority: int
    + UpdateThumbnailAsync(alias: AliasQueryResult, ct: CancellationToken): Task<bool>
}

abstract class ThumbnailStrategy {
    + Priority: int = int.MaxValue
    + UpdateThumbnailAsync(alias, ct): Task<bool>
    # {abstract} UpdateThumbnailCoreAsync(alias, ct): Task<bool>
}

class ThumbnailService {
    - _channel: Channel<AliasQueryResult>
    - _consumers: Task[]
    - _orderedThumbnailStrategies: IEnumerable<IThumbnailStrategy>
    --
    + UpdateThumbnail(queryResult: QueryResult)
    - CanReturnEarly(queryResult): bool
    - ConsumeAsync(): Task
}

class Win32AppThumbnailStrategy {
    + Priority = 100
}

class PackagedAppThumbnailStrategy {
    + Priority = 200
}

class SteamLibraryAppThumbnailStrategy {
    + Priority = 300
}

class FavIconAppThumbnailStrategy {
    + Priority = int.MaxValue
}

class Win32ThumbnailService <<internal>> {
    + GetThumbnail(path: string): ImageSource?
}

class Win32ThumbnailProvider <<internal, static>> {
    + GetThumbnail(fileName, width, height, options): BitmapSource
}

IThumbnailService <|.. ThumbnailService
IThumbnailStrategy <|.. ThumbnailStrategy
ThumbnailStrategy <|-- Win32AppThumbnailStrategy
ThumbnailStrategy <|-- PackagedAppThumbnailStrategy
ThumbnailStrategy <|-- SteamLibraryAppThumbnailStrategy
ThumbnailStrategy <|-- FavIconAppThumbnailStrategy
ThumbnailService o-- IThumbnailStrategy : iterates by Priority
Win32AppThumbnailStrategy --> Win32ThumbnailService : uses (via IStaThreadRunner)
Win32ThumbnailService --> Win32ThumbnailProvider : calls
PackagedAppThumbnailStrategy --> IPackagedAppSearchService : uses
SteamLibraryAppThumbnailStrategy --> IFavIconHttpClient : uses
FavIconAppThumbnailStrategy --> IFavIconService : uses

@enduml
```

`ThumbnailService` orchestrates a chain of `IThumbnailStrategy` implementations.
All non-abstract `IThumbnailStrategy` classes of `Lanceur.Infra.Win32` are registered automatically by reflection
(`AddThumbnailStrategies()`), then sorted by ascending `Priority`.

The chain **stops at the first strategy that returns `true`** (thumbnail resolved). A strategy returns `false`
when it cannot handle the alias, so the next one is tried. If a strategy throws, the exception is logged and
the next strategy is tried.

| Priority       | Strategy                           | Target                                         | Returns `false` when…                |
|----------------|------------------------------------|------------------------------------------------|--------------------------------------|
| 100            | `Win32AppThumbnailStrategy`        | Win32 executables, files and directories       | No icon can be extracted from disk   |
| 200            | `PackagedAppThumbnailStrategy`     | Packaged (UWP / MSIX) applications             | The alias is not a packaged app      |
| 300            | `SteamLibraryAppThumbnailStrategy` | Steam games — downloads the Steam capsule image | The alias is not a Steam game        |
| `int.MaxValue` | `FavIconAppThumbnailStrategy`      | URL aliases — downloads the favicon            | No favicon could be retrieved        |

The base class `ThumbnailStrategy` (template method) performs the common checks before calling
`UpdateThumbnailCoreAsync`. It returns `true` immediately (stopping the chain) when:

- `alias.Thumbnail` points to an existing file;
- the computed cache path (see below) already exists — `alias.Thumbnail` is then set to it if it was empty;
- `alias.FileName` is `null`.

Thumbnail files are stored in `%appdata%\probel\lanceur2\thumbnails\`.
Their filename is derived from the **XxHash64** hash of `alias.FileName` (e.g. `a3f5c8d1e2b4f6a7.png`),
see `ThumbnailExtensions.ResolveThumbnailAbsolutePath()`.
The SQLite `alias.thumbnail` column caches this computed path — it is checked first on load.

---

## Loading Flow

### Producer / consumer pipeline

`ThumbnailService` uses a bounded `System.Threading.Channels.Channel<AliasQueryResult>`:

- `UpdateThumbnail()` performs the early-exit checks, then calls `TryWrite()` on the channel and **returns immediately**.
  If the channel is full, the request may be dropped (an information log is written).
- `ConsumerCount` background tasks read the channel and run the strategy chain for each alias.
- Capacity, full mode and consumer count come from `ThumbnailPipelineSection`
  (`ChannelCapacity`, `ChannelFullMode`, `ConsumerCount`).
- Consumers are started in the constructor and stopped by `DisposeAsync()` (cancellation + channel completion).

> [!WARNING]
> Consumers are not restarted if they crash. If all of them crash, the queue keeps accepting requests but nothing
> processes them.

```plantuml
@startuml
title: Thumbnail management

participant ViewModel                        as vm
participant ThumbnailService                 as ts
queue       Channel                          as ch
participant "Consumer task"                  as cs
participant Win32AppThumbnailStrategy        as w32as
participant PackagedAppThumbnailStrategy     as paas
participant SteamLibraryAppThumbnailStrategy as stas
participant FavIconAppThumbnailStrategy      as fias
participant AliasManagementService           as ams

note right vm
    UpdateThumbnail is called by the ViewModel
    when a search result is displayed (lazy loading).
end note

vm -> ts++: UpdateThumbnail(queryResult)

alt #FF818240 Early exit (CanReturnEarly)
    note right ts
        Returns immediately if any of the following:
        - IsThumbnailDisabled is true
        - queryResult is not an AliasQueryResult
        - Thumbnail file already exists on disk
        - FileName is null or empty
    end note
    vm <-- ts: return
end

ts -> ch: TryWrite(alias)
note right ch: Dropped (and logged)\nif the channel is full
vm <-- ts--: return immediately

== Asynchronously, on one of the consumer tasks ==

cs -> ch: ReadAllAsync()
cs <-- ch: alias

note over cs, fias
    Each strategy first runs the common checks of ThumbnailStrategy:
    thumbnail file exists / cache path exists / FileName is null → return true
end note

' === Priority 100 ===
cs -> w32as++: UpdateThumbnailAsync(alias)
ref over w32as: Win32 flow
cs <-- w32as--: resolved?
alt resolved
    note right cs: stop the chain
else not resolved
    ' === Priority 200 ===
    cs -> paas++: UpdateThumbnailAsync(alias)
    ref over paas: Packaged app flow
    cs <-- paas--: resolved?
    alt resolved
        note right cs: stop the chain
    else not resolved
        ' === Priority 300 ===
        cs -> stas++: UpdateThumbnailAsync(alias)
        ref over stas: Steam flow
        cs <-- stas--: resolved?
        alt resolved
            note right cs: stop the chain
        else not resolved
            ' === Priority int.MaxValue ===
            cs -> fias++: UpdateThumbnailAsync(alias)
            ref over fias: Favicon flow
            cs <-- fias--: resolved?
        end
    end
end

note right ams
    Each strategy that finds a thumbnail sets alias.Thumbnail
    and persists it through AliasManagementService.UpdateThumbnail().
    QueryResult.Thumbnail raises INotifyPropertyChanged —
    the UI reflects the update automatically.
end note

@enduml
```

### Strategy details

```plantuml
@startuml
title: Thumbnail strategies — details

participant Win32AppThumbnailStrategy        as w32as
participant StaThreadRunner                  as sta
participant Win32ThumbnailService            as wts
participant Win32ThumbnailProvider           as wtp
participant PackagedAppThumbnailStrategy     as paas
participant PackagedAppSearchService         as pas
participant SteamLibraryAppThumbnailStrategy as stas
participant FavIconAppThumbnailStrategy      as fias
participant FavIconService                   as fis
participant FavIconDownloader                as fid
participant AliasManagementService           as ams
participant WWW                              as web

== Win32 (Priority 100) ==
w32as -> sta++: RunAsync
sta -> wts++: GetThumbnail(FileName)
wts -> wts: ResolveFullPath (PATH lookup)
wts -> wtp++: GetThumbnail
wts <-- wtp--
sta <-- wts--
w32as <-- sta--
alt #FF818240 No image
    w32as -> w32as: return false
end
w32as -> w32as: CopyToImageRepository
w32as -> ams: UpdateThumbnail(alias)
w32as -> w32as: return true

== Packaged app (Priority 200) ==
alt #FF818240 Not a packaged application
    paas -> paas: return false
end
paas -> pas++: GetByInstalledDirectoryAsync
paas <-- pas--
alt #FF818240 No app found
    paas -> paas: return true
end
paas -> paas: CopyToImageRepository
paas -> ams: UpdateThumbnail(alias)
paas -> paas: return true

== Steam (Priority 300) ==
alt #FF818240 Not a Steam game
    stas -> stas: return false
end
stas -> web++: GET capsule_sm_120.jpg (Steam CDN)
stas <-- web--
alt #FF818240 Status is not OK or save failed
    stas -> stas: return true
end
stas -> stas: SaveThumbnailAsync
stas -> ams: UpdateThumbnail(alias)
stas -> stas: return true

== Favicon (Priority int.MaxValue) ==
fias -> fis++: UpdateFaviconAsync
alt #FF818240 No URL, macro, or malformed URI
    fias <-- fis: null
end
alt #FF818240 Favicon file already exists
    fias <-- fis: favicon path
end
fis -> fid++: RetrieveAndSaveFavicon
alt #FF818240 URL in the "failed" memory cache
    fis <-- fid: false
end
loop DuckDuckGo, Google, site /favicon.png, site /favicon.ico
    fid -> web++: GET favicon
    fid <-- web--
    fid -> fid: SaveThumbnailAsync (stop on first success)
end
fid -> fid: Cache failure (ThumbnailCacheDuration)
fis <-- fid--
fias <-- fis--: favicon path or null
alt #FF818240 null
    fias -> fias: return false
end
fias -> ams: UpdateThumbnail(alias)
fias -> fias: return true

@enduml
```

- Loading is **fire-and-forget**: `UpdateThumbnail()` enqueues the alias and returns immediately.
- `QueryResult.Thumbnail` is observable; WPF binding updates the icon automatically when it changes.
- Once a thumbnail is found, it is persisted to the database via `IAliasManagementService.UpdateThumbnail()`.
- If a thumbnail file already exists on disk, retrieval is skipped entirely.
- Favicon download failures are kept in memory for `CachingSection.ThumbnailCacheDuration` minutes to avoid retrying.

---

## Key Classes

| Class | Role |
|-------|------|
| `ThumbnailService` | Orchestrator — queues aliases in a bounded channel; consumer tasks run the strategies by `Priority` |
| `ThumbnailStrategy` | Abstract base class — common cache checks, then delegates to `UpdateThumbnailCoreAsync` |
| `ThumbnailStrategyExtension` | Registers every `IThumbnailStrategy` of the assembly in DI (`AddThumbnailStrategies()`) |
| `Win32AppThumbnailStrategy` | Extracts icon/thumbnail for Win32 executables, files and directories (on an STA thread) |
| `PackagedAppThumbnailStrategy` | Retrieves logo for UWP / MSIX applications |
| `SteamLibraryAppThumbnailStrategy` | Downloads the Steam capsule image for Steam games |
| `FavIconAppThumbnailStrategy` | Downloads favicon for URL aliases via `FavIconService` |
| `Win32ThumbnailProvider` | P/Invoke wrapper around `IShellItemImageFactory` |
| `Win32ThumbnailService` | Resolves the path (incl. `PATH` lookup), extracts and converts Win32 icons to `ImageSource` |
| `PackagedAppSearchService` | Retrieves UWP app logos via Windows Package API |
| `FavIconService` / `FavIconDownloader` | Downloads favicons; tries DuckDuckGo, Google, then the site root; caches failures |
| `ThumbnailExtensions` | Computes the cache path (`ResolveThumbnailAbsolutePath`) and copies images to the repository |
| `QueryResult` | Observable base model exposing the `Thumbnail` property |
