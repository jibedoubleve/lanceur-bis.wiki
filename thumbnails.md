# Refresh thumbnails

## Description

The process runs every time a search is made through the `ISearchService`. It first identifies whether the item is a Win32 app, a Modern app, or an URL based on the alias. Then, it selects the most efficient method to fetch the thumbnail and saves a copy in a directory for quicker access.

The directory is `%appdata%\probel\lanceur2\thumbnails`.

## Sequence diagram

![Search](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/wiki/jibedoubleve/lanceur-bis/plantuml/thumbnails.plantuml)