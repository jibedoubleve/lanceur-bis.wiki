# Predifined keywords

Some keyword are reserved and have some specific behaviour:

| keyword    | explanation                                 | parameters                       |
| ---------- | ------------------------------------------- | -------------------------------- |
| `add`      | Create a new keyword.                       | The name of the keyword you want |
| `import`   | Automatically import data from **Slickrun** | _N.A._                           |
| `quit`     | Quit the application                        | _N.A._                           |
| `sessions` | List all the sessions                       | _N.A._                           |
| `setup`    | Opens the setup window                      | _N.A._                           |
| `>`        | Execute the parameters in `cmd.exe`         | The command to execute           |
| `version`  | Displays the version of Lanceur             | _N.A._                           |

# Macro

Macro are _hidden_ keywords that can be activated by creating a new alias with a specific text in the `File name` text box

Here are the list:

| macro       | explanation                                                 |
| ----------- | ----------------------------------------------------------- |
| `@centre@`  | Place the search box in the centre of the main screen       |
| `@debug@`   | provide some helpers for debug purpose                      |
| `@fixicon@` | Will change the default icon depending on what the alias is |
| `@guid@`    | Create a new `guid` and save it in the clipboard            |
| `@multi@`   | Will execute a list of macro.                               |

## Configuration
### `@multi@`

In the `Arguments` text box, put the list of alias you want to execute. Separate each alias with one or more `@` (each arobase means a waiting time of 1 second).

### `@fixicon@`

The macro should be used only once when, it'll setup a specific icon when the alias is an URL.

You can execute this macro when you update from version `2.4.0` to `2.5.0`

# Replacement cards

Any occurence of these macro in the `File Name` text box will be replace as follow.

| card  | explanation                                                           |
| ----- | --------------------------------------------------------------------- |
| `$C$` | will replace with the Clipboard in the format most web URLs expect    |
| `$R$` | will replace with the Clipboard                                       |
| `$I$` | will replace with typed parameters                                    |
| `$W$` | will replace with typed parameters in the format most web URLs expect |