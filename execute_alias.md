# Execute an alias from a command line

## How is a command line structured? 
 > command arg1 arg2 arg3

* If the *command line* starts with `$ & | @ # ( ) § ! { } - _ \\ + - * / = < >  ; : % ` then the command is this character
 * Otherwise everything before the first *space* is the command
 * Everything after the first *space* is the arguments

## Sequence diagram

> [!TIP]
> To render the diagram of this page, install the *PlantUML for GitHub* browser extension (see [Home](Home)).

```plantuml
@startuml
participant MainViewModel         as mvm
participant ExecutionService      as exm
participant LuaManager            as lua
participant WildCardService       as wcm
participant ISelfExecutable       as ise
database    SQLite                as dbr

alt #LightPink Is SelectedResult is ""null""
     mvm --> mvm: **Stop**
end

alt #LightPink Execution confirmation refused
    mvm --> mvm: **Stop**
end
note right
    If alias is **not** configured to ask confirmation
    then process continues as if user has confirmed
end note

mvm ->  exm++: OnExecute()

alt #LightPink request is ""null""
    mvm <-- exm: **Stop**    
end

alt #LightPink Request is not executable
    mvm <-- exm: **Stop** 
end

exm ->  dbr++: Set usage
exm <-- dbr--

alt Is ""AliasQueryResult""
    alt #LightGreen Is UWP
        exm -> exm: Configure ""ProcessStartInfo"" \n& Execute process
        mvm <-- exm: response
        
    else Is regular Process
        exm -> lua++: Execute Lua script
        exm <-- lua--
        exm -> wcm++: Replace rewildcards on ""Parameters""
        exm <-- wcm--
        exm -> wcm++: Replace rewildcards on ""Arguments""
        exm <-- wcm--
        
        exm -> exm: Configure ""ProcessStartInfo"" \n& Execute process
        mvm <-- exm: response

    else #LightGreen Is ""ISelfExecutable""        
        exm -> ise++: Execute
        exm <-- ise--: 
        note left of ise
            The implementation of the
            behaviour can change 
            from an alias to another
        end note
        mvm <-- exm--: response      
    end

alt response has result
    mvm --> mvm: Update UI 
end
note right
    Update the UI with the result 
    of the execution of the alias. 
end note

@enduml
```