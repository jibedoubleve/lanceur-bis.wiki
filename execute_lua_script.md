# Execute Lua script

## How does it work?

If a Lua script is configured for the alias, it will be executed. This script is designed to apply logic that modifies the alias's FileName and/or Parameters.

## Sequence diagram

> [!TIP]
> To render the diagram of this page, install the *PlantUML for GitHub* browser extension (see [Home](Home)).

```plantuml
@startuml
participant ExecutionManager as ema
participant LuaManager       as lua

ema -> lua++: ExecuteScript 
ema <-- lua--: ScriptResult

ema -> ema: Update Query
@enduml
```