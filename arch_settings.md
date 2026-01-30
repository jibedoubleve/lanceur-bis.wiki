# Settings

This is the architecture of the settings used in the application. 

## Diagram

![Search](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/arch_settings.plantuml)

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
