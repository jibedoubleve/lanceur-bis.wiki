# To create a new plugin

> You need to be under Windows to create plugins

## Develop the plugin
  
  - Create a library project: `dotnet new classlib`
  - Add SDK in your project: `dotnet add package Lanceur.Core.Plugins`
   
## Release the plugin

  - Build the project: `dotnet build -c release` 
  - Create a `plugin.config.json` file:
```json
{
  "name": "Name of the plugin",
  "author": "your_name",
  "dll": "<path_of_the_main_dll>",
  "appMinVersion": "<min_version_of_lanceur_supported>",
  "pluginVersion": "<version_of_the_plugin>", // In case of doubt, just leave 2.3.0
  "description":"<description_of_the_plugin>",
}
```

  - zip the `manifest.json` and all the `.dll` files. Name the file like this `<name_of_plugin>-<version>.lpk`. 
> ❗️❗️❗️The extension `.lpk` is important

## Plublish in the repository

> 🚧 Work in progress 🚧