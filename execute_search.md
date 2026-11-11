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
participant MainViewModel          as mvm
participant QueryInputTracker      as qit
participant SearchService          as srs
participant Stores                 as srt
participant MacroAliasExpander     as mae

note over mvm
    The search is initiated by a watchdog.
    When no key is pressed for SearchBox.SearchDelay,
    the search process begins.
end note

mvm -> qit++: Track(Query)
mvm <-- qit--: TrackingReport
alt Empty and ShowResult is false
    mvm -> mvm: Clear()
else EnteringParameters
    mvm -> mvm: Send AlignParametersMessage
else Deleting
    mvm -> mvm: Send SetQueryMessage
end

mvm -> srs++: SearchAsync(Results, query, ShowResult)
note right srs
    SearchService fills the ViewModel's
    Results list in place (no return value).
end note

alt #4AC26B40 Empty query and ShowResult is true
    srs -> srt++: GetAll (all stores, parallel)
    srs <-- srt--: IEnumerable<QueryResult>
    srs -> mae++: Expand macros
    srs <-- mae--
    srs -> srs: Sort (Count desc, then Name)
    srs -> srs: Results.ReplaceWith(...)
else Empty query and ShowResult is false
    srs -> srs: Results.Clear()
else Non-empty query
    srs -> srs: GetAliveStores(query)\n(IsAlive + IdleOthers)

    alt #D4A72C40 Incremental prefix filtering (CanPrune)
        note over srs
            Same alive stores as for the previous query
            AND every alive store confirms it can prune
            (e.g. "go" → "goo").
        end note
        srs -> srt++: PruneResult (each alive store)\n(filter Results in place)
        srs <-- srt--: removed item count
    else Full search
        alt A store stunts the others (IdleOthers = true)
            srs -> srt++: ""Store.Search"" (that single store)
            srs <-- srt--: IEnumerable<QueryResult>
        else __No__ store stunts the other stores
            srs -> srt++: ""Store.Search"" (all alive stores, parallel)
            srs <-- srt--: IEnumerable<QueryResult>
        end

        srs -> srs: Save query in each result\n(OriginatingQuery)
        srs -> mae++: Expand macros
        srs <-- mae--
        srs -> srs: Sort (Count desc, then Name)
        srs -> srs: Bubble up exact match
        srs -> srs: Results.ReplaceWith(...)\nor "No result found"
    end
end

srs -> srs: Remember query as _previousQuery

mvm <-- srs--

mvm -> mvm: SelectedResult = first result
mvm -> mvm: Compute suggestion

@enduml
```

## Starting a search

`MainViewModel` owns a watchdog configured with `SearchBox.SearchDelay`: the search starts once the user stops typing
for that delay. Before calling `SearchService`, the query goes through `QueryInputTracker`, which returns a
`TrackingReport`:

| Report               | Action                                                                    |
|----------------------|---------------------------------------------------------------------------|
| `Empty`              | Clears query, suggestion and results (only when `ShowResult` is disabled) |
| `EnteringParameters` | Aligns the parameters with the suggestion (`AlignParametersMessage`)      |
| `Deleting`           | Resets the query text (`SetQueryMessage`)                                 |

After the search, the first result is selected and the suggestion is computed from it.

When the window is shown, `DisplayResultsIfAllowed()` runs an empty search with `doesReturnAllIfEmpty = true`
if `SearchBox.ShowResult` is enabled, so all the aliases are displayed before anything is typed.

`ISearchService.SearchAsync(IList<QueryResult> destination, Cmdline query, bool doesReturnAllIfEmpty)` does not
return the results: it **modifies `destination` in place** (the observable `Results` collection of the ViewModel).

## Incremental prefix filtering

When the user types successive characters in the search box, `SearchService` avoids a full store re-query whenever possible by applying **incremental prefix filtering** (pruning).

### Alive stores

`GetAliveStores(query)` keeps the stores for which `store.Orchestration.IsAlive(query)` is `true`.
If one of them has `IdleOthers = true`, only the first such store is kept.
This selection is used by both the pruning path and the full search path.

### Decision: CanPrune

Before dispatching a search, `SearchService.CanPrune()` evaluates whether the new query is a *refinement* of the previous one:

- Returns `false` if there is no previous query or the previous query was empty.
- Returns `false` if the set of alive stores differs between the previous and the current query
  (e.g. the user just finished typing a store shortcut, so the current results come from other stores).
- Returns `true` only when **every** alive store reports `CanPruneResult(previous, current) == true`.

Each store owns its own pruning semantics. The default implementation in `StoreBase` checks that `current.Name`
starts with `previous.Name` (case-insensitive). Stores can override it, using the `OverrideCanPruneResult` /
`OverridePruneResult` helpers of `StoreBase`:

| Store                       | Pruning behaviour                                                       |
|-----------------------------|-------------------------------------------------------------------------|
| `StoreBase` (default)       | Prefix match on `Name`                                                  |
| `AdditionalParametersStore` | Own refinement rule on `Name`; never prunes when the current name is empty |
| `BookmarksStore`            | Own refinement rule on `Parameters`; never prunes when the previous parameters are empty |
| `SteamGameStore`            | Own refinement rule on `Parameters`                                     |
| `CalculatorStore`           | Never prunes — expression results cannot be filtered client-side       |
| `EverythingStore`           | Never prunes — always re-queries Everything                             |

### Pruning path

When `CanPrune` returns `true`, `PruneResults` is called instead of a full search.
Each alive store's `PruneResult(destination, previous, current)` removes from the shared result list the items that
**matched the previous query but no longer match the current one**. Items that did not match the previous key
(e.g. results from another store) are left untouched. The list is modified **in place**.

Stores are unaware of orchestration in this path: `PruneResult` is a pure filtering operation applied to whatever is currently in the destination list — the store has no knowledge of which other stores are active or why it was called.

### Full search path

When `CanPrune` returns `false`, the standard search runs:

1. Alive stores are determined via `GetAliveStores(query)` (see above).
2. Every selected store executes `Search` in parallel (a single store when `IdleOthers` applies).
3. Each result receives the query in `OriginatingQuery`.
4. Results are formatted for display: aliases are upgraded to executable macros by `IMacroAliasExpanderService`,
   then sorted by `Count` (descending) and `Name`.
5. Any exact name match (case-insensitive) is promoted to the top of the list.
6. `destination` is replaced with the results, or with a single *"No result found"* item if there is none.

### Empty query

- If `doesReturnAllIfEmpty` is `true`, `GetAll()` is called on **all** stores in parallel, and the results are
  formatted for display (macro expansion + sort) as above.
- Otherwise, `destination` is cleared.

After every path, the current query is saved as `_previousQuery` to be used in the next `CanPrune` evaluation.

## Thumbnails

Thumbnails are **not** requested by `SearchService` nor at the end of the search. Each result item template
(`Templates.xaml`) triggers `LoadThumbnailCommand` on its `Loaded` event, which calls
`IThumbnailService.UpdateThumbnail()`. Only the items actually materialised by the list are processed.
See [Thumbnail System](arch_thumbnails) for the details.
