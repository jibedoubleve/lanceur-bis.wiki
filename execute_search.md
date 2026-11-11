# Search an alias from a command line

## Index

| Name               | Definition                                                                      |
|--------------------|---------------------------------------------------------------------------------|
| **Alias**          | a short name used to launch a specific application with specific arguments      |
| **Plugin**         | special command with a UI (or not)                                              |
| **Repository**     | a list of shortcuts managed by something else than *Lanceur*                    |
| **Macro**          | special keyword used in a shortcut (ie: @MULTI@ that launches multiple aliases) |
| **Internal Alias** | a keyword reserved by *Lanceur*                                                 |

## Sequence diagram

> [!TIP]
> To render the diagram of this page, install the *PlantUML for GitHub* browser extension (see [Home](Home)).

```plantuml
@startuml
title Search Process
participant MainViewModel       as mvm
participant SearchService       as srs
participant Stores              as srt
participant ThumbnailService    as thm

note over mvm
    The search is initiated by a watchdog.
    When no key is pressed for a moment,
    the search process begins.
end note
mvm ->  srs ++: SearchAsync(query)

alt #lightGreen Configured to show all (empty query)
    srs -> srt++: GetAll
    srs <-- srt--: IEnumerable<QueryResult>
    mvm <- srs: IEnumerable<QueryResult>
end

srs -> srs: Get alive stores\n(store.Orchestration.IsAlive)

alt #lightYellow Incremental prefix filtering (CanPrune)
    note over srs
        The new query extends the previous one
        (e.g. "go" → "goo") and every alive store
        confirms it can prune its own results.
    end note
    srs -> srt++: PruneResult\n(filter existing result list in place)
    srs <-- srt--: removed item count
else Full search
    alt A store stunts the others (IdleOthers = true)
        srs -> srt++: ""Store.Search"" (single store)
        srs <-- srt--: IEnumerable<QueryResult>
    else __No__ store stunts the other stores
        srs -> srt++: ""Store.Search"" (all alive stores, parallel)
        srs <-- srt--: IEnumerable<QueryResult>
    end

    srs -> srs: Save query in each result
    srs -> srs: Sort results
    srs -> srs: Bubble up exact match
end

srs -> srs: Remember query as previousQuery

mvm <-- srs--: IEnumerable<QueryResult>

mvm -> thm++: UpdateThumbnail (per result)
mvm <-- thm--

@enduml
```

## Incremental prefix filtering

When the user types successive characters in the search box, `SearchService` avoids a full store re-query whenever possible by applying **incremental prefix filtering** (pruning).

### Decision: CanPrune

Before dispatching a search, `SearchService.CanPrune()` evaluates whether the new query is a *refinement* of the previous one:

- Returns `false` if there is no previous query or the previous query was empty.
- Returns `true` only when **every** alive store reports `CanPruneResult(previous, current) == true`.

Each store owns its own pruning semantics. The default implementation in `StoreBase` checks that `current.Name` starts with `previous.Name`. A store can override this — for example, `CalculatorStore` always returns `false` because expression results cannot be filtered client-side.

### Pruning path

When `CanPrune` returns `true`, `PruneResults` is called instead of a full search.  
Each store's `PruneResult(destination, previous, current)` removes from the shared result list every item that no longer matches `current`. The list is modified **in place**.

Stores are unaware of orchestration in this path: `PruneResult` is a pure filtering operation applied to whatever is currently in the destination list — the store has no knowledge of which other stores are active or why it was called.

### Full search path

When `CanPrune` returns `false`, the standard search runs:

1. Alive stores are determined via `store.Orchestration.IsAlive(query)`.
2. If a store has `IdleOthers = true`, only that store's `Search` is executed.
3. Otherwise all alive stores execute `Search` in parallel.
4. Results are sorted and any exact name match is promoted to the top of the list.

After either path, the current query is saved as `_previousQuery` to be used in the next `CanPrune` evaluation.