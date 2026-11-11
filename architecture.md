# Assembly Dependencies

> [!TIP]
> To render the diagram of this page, install the *PlantUML for GitHub* browser extension (see [Home](Home)).

```plantuml
@startuml Assembly Dependencies

!define CORE_COLOR #54AEFF40
!define INFRA_COLOR #FB8F4440
!define UI_COLOR #C297FF40
!define LIB_COLOR #D4A72C40

skinparam component {
  BackgroundColor<<core>> CORE_COLOR
  BackgroundColor<<infra>> INFRA_COLOR
  BackgroundColor<<ui>> UI_COLOR
  BackgroundColor<<lib>> LIB_COLOR
  BorderColor #8C959F
  ArrowColor #8C959F
}

' Core Layer
package "Core" {
  [Lanceur.SharedKernel] <<core>>
  [Lanceur.Core] <<core>>
  [Lanceur.Scripts] <<core>>
}

' Infrastructure Layer
package "Infrastructure" {
  [Lanceur.Infra] <<infra>>
  [Lanceur.Infra.SQLite] <<infra>>
  [Lanceur.Infra.Win32] <<infra>>
}

' Libraries
package "Libraries" {
  [Everything.Wrapper] <<lib>>
  [System.SQLite.Updater] <<lib>>
  [System.Web.Bookmarks] <<lib>>
}

' UI Layer
package "UI" {
  [Lanceur.Ui.Core] <<ui>>
  [Lanceur.Ui.WPF] <<ui>>
}

' Core Dependencies
[Lanceur.Core] --> [Lanceur.SharedKernel]

' Infrastructure Dependencies
[Lanceur.Infra] --> [Lanceur.Core]
[Lanceur.Infra] --> [Lanceur.SharedKernel]
[Lanceur.Infra] --> [Everything.Wrapper]
[Lanceur.Infra] --> [System.Web.Bookmarks]

[Lanceur.Infra.SQLite] --> [Lanceur.Core]
[Lanceur.Infra.SQLite] --> [Lanceur.Infra]
[Lanceur.Infra.SQLite] --> [System.SQLite.Updater]

[Lanceur.Infra.Win32] --> [Lanceur.Core]
[Lanceur.Infra.Win32] --> [Lanceur.Infra]

' Library Dependencies
[System.Web.Bookmarks] --> [Lanceur.SharedKernel]

' UI Dependencies
[Lanceur.Ui.Core] --> [Lanceur.Core]
[Lanceur.Ui.Core] --> [Lanceur.Infra]
[Lanceur.Ui.Core] --> [Lanceur.Infra.SQLite]
[Lanceur.Ui.Core] --> [Lanceur.Infra.Win32]
[Lanceur.Ui.Core] --> [Lanceur.Scripts]

[Lanceur.Ui.WPF] --> [Lanceur.Ui.Core]

' Legend
'legend right
'  |= Color |= Layer |
'  | <back:CORE_COLOR>   </back> | Core |
'  | <back:INFRA_COLOR>   </back> | Infrastructure |
'  | <back:UI_COLOR>   </back> | UI |
'  | <back:LIB_COLOR>   </back> | Libraries |
'endlegend

@enduml
```