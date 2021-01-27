## Basic commands
|   Command                                  |   Description                                                                                           |
| :----------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| `schwi.help [command]`                     | Displays the help command, optionally you can add a command on top so it displays help for that command |
| `schwi.ping`                               | Check the bots ping                                                                                     |
| `schwi.list [channel] [page]`              | Lists all feeds in the specified channel (or the current server if no channel specified)                |
| `schwi.find <name>`                        | Lists all feeds with the specified name (capitalization doesn't matter)                                 |

## Manage feeds
|   Command                                  |   Description                                                                                           |
| :----------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| `schwi.add <channel> <url> <name>`         | Adds a new feed                                                                                         |
| `schwi.remove <name>`                      | Removes the specified feed (does nothing if there's more than one feed with the same name)              |
| `schwi.removeall <name>`                   | Removes all feeds with the same name                                                                    |
| `schwi.removeurl <url>`                    | Removes all feeds with the specified url                                                                |
| `schwi.move <name> <new channel>`          | Moves the specified feed to a different channel                                                         |

Note: These obviously only affect the feeds in the server the command was used.  
This bot is still a WIP so editing feeds can be a pain currently, it might be better to just simply remove feeds and re-add them if they have to be edited.

## Owner commands
|   Command                                  |   Description                                                                                           |
| :----------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| `schwi.shutdown`                           | Shuts the bot down                                                                                      |
| `schwi.reboot`                             | Restarts the bot                                                                                        |
| `schwi.setstatus <status>`                 | Changes the online status of the bot (can be `online`, `idle`, `dnd` or `invisible`)                    |
| `schwi.setactivity <type> <name>`          | Changes the bots activity (type can be `PLAYING`, `WATCHING`, `LISTENING`, `STREAMING`)                 |
| `schwi.setpresence <status> <type> <name>` | Changes the bots presence (status & activity - see above), url has to be changed manually in the config |
| `schwi.delayscan <hours>`                  | Delays the next scan by the specified amount of hours                                                   |

## Rich Presence commands (owner-only)
|   Command                                  |   Description                                                                                           |
| :----------------------------------------: | :-----------------------------------------------------------------------------------------------------: |
| `schwi.startrpc <name>`                    | Starts the selected Rich Presence entry                                                                 |
| `schwi.stoprpc`                            | Stops Rich Presence                                                                                     |

Note: Rich Presence currently has to be setup manually by editing database.json.