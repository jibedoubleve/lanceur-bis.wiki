# Loading plugins

## Role of different parts of the plugin loading

| Participant       | Definition                                                                                                                          |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `PluginStore`       | Is the repository of all the plugins. User query this repository for plugins                                                        |
| `PluginManager`     | The role of this manager is to load the `Assembly` and return the instance of all the plugins contained (that implements `IPlugin`) |
| `PluginLoadContext` | `PluginManager` uses this to load the assembly                                                                                      |
| `PluginButler`      | Is the manager in charge of making execution plans for installation or desinstallation                                              |

## Load plugins
### Sequence diagram

![Search](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/plugin_load.plantuml)

## Manage plugins

### Install plugin
![Search](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/plugin_install.plantuml)

### Uninstall plugin
![Search](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/plugin_uninstall.plantuml)