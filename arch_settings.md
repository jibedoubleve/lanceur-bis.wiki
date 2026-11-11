# Settings

This is the architecture of the settings used in the application. 

## Diagram

> [!TIP]
> To render this diagram, install the *PlantUML for GitHub* browser extension (see [Home](Home)).

```plantuml
@startuml Settings Architecture

title Settings Architecture - Adding a New Setting

skinparam packageStyle rectangle
skinparam componentStyle rectangle

package "1. Core Models" {
    class ApplicationSettings {
        +HotKeySection HotKey
        +WindowSection Window
        +SearchBoxSection SearchBox
        +StoreSection Store
        +PositionSection Position
        +CachingSection Caching
        +GithubSection Github
        +ReconciliationSection Reconciliation
        +ResourceMonitorSection ResourceMonitor
        +TelemetrySection Telemetry
        --
        Add new section property here
    }

    class InfrastructureSettings {
        +string DbPath
        +LogEventLevel MinimumLogLevel
        +TelemetrySection Telemetry
        --
        For infrastructure settings only
    }

    package "Sections" {
        class "YourNewSection" as NewSection {
            +string NewProperty
            +int AnotherProperty
            --
            Create in Sections folder
        }
    }

    ApplicationSettings *-- NewSection : "contains"
}

package "2. Storage Layer" {
    interface IApplicationSettingsProvider {
        +ApplicationSettings Current
        +Load()
        +Save()
        +Edit(Action<ApplicationSettings>)
    }

    interface IInfrastructureSettingsProvider {
        +InfrastructureSettings Current
        +Load()
        +Save()
    }

    class SQLiteApplicationSettingsProvider {
        Stores as JSON in SQLite
        --
        No changes needed
    }

    class JsonInfrastructureSettingsProvider {
        Stores in settings.json
        --
        No changes needed
    }

    IApplicationSettingsProvider <|.. SQLiteApplicationSettingsProvider
    IInfrastructureSettingsProvider <|.. JsonInfrastructureSettingsProvider
}

package "3. Facade" {
    interface IConfigurationFacade {
        +ApplicationSettings Application
        +InfrastructureSettings Local
        +Load()
        +Save()
        +Reload()
        +event Updated
    }

    class ConfigurationFacadeService {
        Orchestrates both providers
        --
        No changes needed
    }

    IConfigurationFacade <|.. ConfigurationFacadeService
    ConfigurationFacadeService --> IApplicationSettingsProvider
    ConfigurationFacadeService --> IInfrastructureSettingsProvider
}

package "4. ViewModel Layer" {
    class ApplicationSettingsViewModel {
        +YourNewProperty : string
        --
        +MapSettingsFromDbToUi()
        +MapSettingsFromUiToDb()
        +SaveSettings()
        --
        Add property and mappings
    }

    ApplicationSettingsViewModel --> IConfigurationFacade : uses
}

package "5. View Layer" {
    class ApplicationSettingsView <<XAML>> {
        Bind to ViewModel properties
        --
        Add UI controls
    }

    ApplicationSettingsView --> ApplicationSettingsViewModel : binds
}

note right of NewSection
  **Step 1: Create Section**
  Path: src/Lanceur.Core/
        Configuration/Sections/

  Define properties with defaults
end note

note right of ApplicationSettings
  **Step 2: Add to Settings**
  Path: src/Lanceur.Core/
        Configuration/Configurations/
        ApplicationSettings.cs

  Add: public YourNewSection
       YourNew { get; set; } = new();
end note

note right of ApplicationSettingsViewModel
  **Step 3: Update ViewModel**
  Path: src/UI/Lanceur.Ui.Core/
        ViewModels/Pages/
        ApplicationSettingsViewModel.cs

  1. Add [ObservableProperty]
  2. Map in FromDbToUi()
  3. Map in FromUiToDb()
  4. Add to reboot list if restart needed
end note

note right of ApplicationSettingsView
  **Step 4: Update View**
  Path: src/UI/Lanceur.Ui.WPF/
        Views/Pages/
        ApplicationSettingsView.xaml

  Add UI controls bound to
  ViewModel properties
end note

@enduml
```

## How to handle changes

  Files to modify/create when adding a new setting:

  1. Create `Lanceur.Core/Configuration/Sections/YourNewSection.cs` - Define the section with properties and defaults
  2. Modify `Lanceur.Core/Configuration/Configurations/ApplicationSettings.cs` - Add the section property
  3. Modify `Lanceur.Ui.Core/ViewModels/Pages/ApplicationSettingsViewModel.cs` - Add:
    - [ObservableProperty] for UI binding
    - Mapping in `MapSettingsFromDbToUi()`
    - Mapping in `MapSettingsFromUiToDb()`
    - Optionally add to reboot list if restart is required
  4. Modify `Lanceur.Ui.WPF/Views/Pages/ApplicationSettingsView.xaml` - Add UI controls

  The storage layer (SQLite for app settings, JSON file for infrastructure settings) and the facade are auto-handled and require no changes.
