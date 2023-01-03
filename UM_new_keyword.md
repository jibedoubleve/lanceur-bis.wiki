# Create a new keyword

There are two ways to create a new shortcut

## Going to the configuration window

1. Type `setup`
2. Go to the tab `keywords`

## With the keyword `add`

Type `Add <the_keyword_you_want>`, a window appear:

## Create shortcuts (UI)

![img](./assets/2_setup.png)

1. Type the name of the _shortcut_ you want to configure. 
2. Set the _path_ of the shortcut. 
    > The path can be:
    >  * the path of an executable
    >  * a path to a directory
    >  * an URL
3. As a convenience you can use the _cross_ to infer the executable.
    > Drag and drop the cross on a window and _Lanceur_ will infer the path of the executable
4. Add the argument that will be used when launching the executable
5. `RunAs` can be:
    * `Admin`: launch the application with administration privileges
    * `CurrentUser`: launch the application with the privilege of the current user
6. `StartMode` can be:
    * `Default`: keep default configuration of the app
    * `Maximized`: start in fullscreen
    * `Minimized`: start minimised in the taskbar
7. The _working directory_ is the path that will be specified to the program as the working directory when starting it.
8. Some notes user can add to the shortcut.

# Predifined keywords

Some keyword are reserved and have some specific behaviour:

| keyword      | explanation                                           | parameters                       |
| ------------ | ----------------------------------------------------- | -------------------------------- |
| `add`        | Create a new keyword.                                 | The name of the keyword you want |
| `centre`     | Centre the window in the middle of the main screen    | _N.A._                           |
| `clear`      | Clears the database. :exclamation: Erase the database | _N.A._                           |
| `guid`       | Put a new guid into the clipboard                     | _N.A._                           |
| `import`     | Automatically import data from __Slickrun__           | _N.A._                           |
| `quit`       | Quit the application                                  | _N.A._                           |
| `sessions`   | List all the sessions                                 | _N.A._                           |
| `switch`     | Switch to another session                             | The name of the session          |
| `setup`      | Opens the setup window                                | _N.A._                           |
| `statistics` | Displays statistics on the usage                      | _N.A._                           |
| `version`    | Displays the version of Lanceur                       | _N.A._                           |

# Replacement macros

Any occurence of these macro in the `File Name` text box will be replace as follow.

| macro | explanation                                                           |
| ----- | --------------------------------------------------------------------- |
| `$C$` | will replace with the Clipboard in the format most web URLs expect    |
| `$R$` | will replace with the Clipboard                                       |
| `$I$` | will replace with typed parameters                                    |
| `$W$` | will replace with typed parameters in the format most web URLs expect |
