# Execute an alias from a command line

## How is a command line structured?
 > command arg1 arg2 arg3

The command line is parsed by `Cmdline.Parse()` (see `CmdlineManager`):

* Leading whitespaces are ignored.
* If the *command line* starts with one of the special characters below, the command is this character,
  **repeated as long as the same character follows** (e.g. `$$foo` → command `$$`, arguments `foo`):

  `` $ & | @ # ) § ! { } _ \ + - * / = < > , ; : % ? . ``

* Otherwise everything before the first *space* is the command.
* Everything after the command is the arguments (`Cmdline.Parameters`).

## Sequence diagram

> [!TIP]
> To render the diagram of this page, install the *PlantUML for GitHub* browser extension (see [Home](Home)).

```plantuml
@startuml
title Alias Execution
participant MainViewModel      as mvm
participant ExecutionService   as exm
database    SQLite             as dbr
participant LuaManager         as lua
participant WildcardService    as wcm
participant ProcessLauncher    as prc
participant ISelfExecutable    as ise

mvm -> mvm: Flush search watchdog\n(SelectedResult matches the query)

alt #FF818240 SelectedResult is ""null""
    mvm --> mvm: **Stop**
end

alt #FF818240 Execution confirmation refused
    mvm --> mvm: **Stop**
end
note right
    If the alias is **not** configured to ask confirmation
    (IsExecutionConfirmationRequired) then the process
    continues as if the user has confirmed
end note

mvm -> exm++: ExecuteAsync(ExecutionRequest(SelectedResult, query, runAsAdmin))

alt #FF818240 QueryResult is not ""IExecutable""
    mvm <-- exm: ""NoResult""
end

exm -> dbr++: SetUsage
exm <-- dbr--

alt ""AliasQueryResult""
    exm -> exm: IsElevated = runAsAdmin
    opt Delay > 0
        exm -> exm: Wait Delay seconds
    end

    alt #4AC26B40 Is UWP (packaged app)
        exm -> exm: ""package:"" → ""shell:AppsFolder\\""
        alt Elevated
            exm -> prc: Start(file, verb "runas")
        else Regular user
            exm -> prc: Start(explorer.exe file)
        end
    else Regular process
        exm -> lua++: ExecuteScript (if alias has a Lua script)
        exm <-- lua--: ScriptResult (FileName, Parameters)
        alt #FF818240 Script cancelled
            exm --> exm: **Stop** (nothing executed)
        end
        exm -> wcm++: Replace wildcards on script ""FileName""
        exm <-- wcm--
        exm -> wcm++: Replace wildcards on alias ""Parameters""
        exm <-- wcm--
        exm -> exm: Build ProcessContext\n(args, WorkingDirectory, StartMode,\nverb "runas" if elevated or RunAs = Admin)
        exm -> prc: Start(ProcessContext)
    end
    mvm <-- exm: ""NoResult""

else ""ISelfExecutable""
    exm -> exm: IsElevated = runAsAdmin
    exm -> prc++: Start(executable, OriginatingQuery)
    prc -> ise++: ExecuteAsync(cmdline)
    note right of ise
        The implementation of the
        behaviour can change
        from an alias to another
    end note
    prc <-- ise--: IEnumerable<QueryResult>
    exm <-- prc--
    mvm <-- exm--: ExecutionResponse.FromResults(...)
end

mvm -> mvm: Send KeepAliveMessage(HasResult)
alt response has result
    mvm -> mvm: Results = response.Results
end
note right
    The window stays open and displays
    the results of the execution.
end note

@enduml
```

## Details

### Entry point

`MainViewModel.OnExecute(bool runAsAdmin)`:

1. Flushes the search watchdog, so that a pending search is executed and `SelectedResult` matches the current query.
2. Stops if there is no `SelectedResult`.
3. Asks for confirmation when `SelectedResult.IsExecutionConfirmationRequired` is `true`.
4. Calls `IExecutionService.ExecuteAsync(new ExecutionRequest(SelectedResult, Cmdline.Parse(Query), runAsAdmin))`.
5. Sends a `KeepAliveMessage(response.HasResult)`: the window stays open when the execution returned results.
6. Replaces `Results` with the returned results, if any.

Any exception is logged and displayed as a global error notification.

### Alias (`AliasQueryResult`)

- The usage is recorded in the database (`IAliasRepository.SetUsage`) before execution.
- `IsElevated` is set from the request (`runAsAdmin`).
- If `Delay > 0`, the execution waits `Delay` seconds.
- **Packaged app (UWP / MSIX)**: `package:` is replaced by `shell:AppsFolder\`. The app is started through
  `explorer.exe` for a regular user, or directly with the `runas` verb when elevated.
- **Regular process**:
  1. The Lua script (if any) is executed with `FileName` and the query parameters as context.
     If the script sets `IsCancelled`, nothing is executed.
  2. Wildcards are replaced in the `FileName` returned by the script and in the alias `Parameters`,
     using the query parameters as values.
  3. If the alias `Parameters` contain no wildcard, the query parameters are appended to the arguments.
  4. The process is started by `IProcessLauncher` with `UseShellExecute = true`, the alias `WorkingDirectory`
     and `StartMode`. The verb is `runas` when `IsElevated` or `RunAs == Admin`, `open` otherwise.
- An alias always returns `ExecutionResponse.NoResult`. A failure is rethrown as an `InvalidDataException`
  (*"Check the path of the executable or the URL"*).

### Self executable (`ISelfExecutable`)

Reserved aliases (`ReservedAliases/*`) and macros (`MacroQueryResult`) implement `ISelfExecutable` through
`SelfExecutableQueryResult`. `IsElevated` is set from the request, then
`IProcessLauncher.Start(executable, cmdline)` calls `executable.ExecuteAsync(cmdline)`. The returned
`QueryResult`s are wrapped in an `ExecutionResponse` and displayed in the search window.

### Multiple execution

`IExecutionService.ExecuteMultiple(queryResults, delay)` (used by the `@MULTI@` macro) starts every alias in
fire-and-forget mode, each one waiting an additional `delay` (cumulative). Errors are logged and reported as a
warning notification; it always returns `NoResult`.
