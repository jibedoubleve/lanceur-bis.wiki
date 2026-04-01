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

![Search](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/search.plantuml)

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