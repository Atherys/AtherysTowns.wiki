## Resident
| Command                       | Permission                       | Description                           |
| ----------------------------- | -------------------------------- | ------------------------------------- |
| `/resident`, `/res`           | `atherystowns.resident.base`     | Base resident command                 |
| `/resident info <player>`     | `atherystowns.resident.info`     | Displays information about a resident |
| `/resident friend <player>`   | `atherystowns.resident.friend`   | Adds a player as a friend             |
| `/resident unfriend <player>` | `atherystowns.resident.unfriend` | Removes a player as a friend          |

## Plot
| Command                                       | Permission                             | Description                                              |
| --------------------------------------------- | -------------------------------------- | -------------------------------------------------------- |
| `/plot`, `/p`                                 | `atherystowns.plot.base`               | Base plot command                                        |
| `/plot info`, `/plot here`                    | `atherystowns.plot.info`               | Displays information about the plot you're standing on   |
| `/plot select A`                              | N/A                                    | Selects corner A for plot manipulation                   |
| `/plot select B`                              | N/A                                    | Selects corner B for plot manipulation                   |
| `/plot select clear`                          | N/A                                    | Clears your currently selected points                    |
| `/plot border <true/false>`                   | `atherystowns.plot.border`             | Displays outline for town plots                          |
| `/plot rename <new name>`                     | `atherystowns.town.plot.rename`        | Renames the plot at your location                        |
| `/plot grant <player>`                        | `atherystowns.town.plot.grant`         | Grants the player the plot you're standing on            |
| `/plot permission`                            | `atherystowns.plot.modify_permissions` | Base plot command                                        |
| `/plot permission info`                       | `atherystowns.plot.permission.info`    | Lists all permissions for each group in the current plot |
| `/plot permission list`                       | `atherystowns.plot.permission.list`    | Lists all world permissions                              |
| `/plot permission grant <type> <permission>`  | `atherystowns.plot.permission.grant`   | Grant permission to plot group                           |
| `/plot permission revoke <type> <permission>` | `atherystowns.plot.permission.revoke`  | Revoke permission from plot group                        |

## Town
| Command                                          | Permission                       | Description                                                                                |
| ------------------------------------------------ | -------------------------------- | ------------------------------------------------------------------------------------------ |
| `/town`, `/t`                                    | `atherystowns.town.base`         | Base town command                                                                          |
| `/town info <town>`                              | `atherystowns.town.info`         | Displays information about a town                                                          |
| `/town create <name>`                            | `atherystowns.town.create`       | Creates a town                                                                             |
| `/town ruin`                                     | `atherystowns.town.ruin`         | Deletes your town                                                                          |
| `/town claim`                                    | `atherystowns.town.plot.claim`   | Claims a plot in the town                                                                  |
| `/town unclaim`, `/town abandon`                 | `atherystowns.town.plot.unclaim` | Unclaims a plot from your town                                                             |
| `/town join <town>`                              | `atherystowns.town.join`         | Joins a town                                                                               |
| `/town invite <player>`                          | `atherystowns.town.invite`       | Invites a player to your town                                                              |
| `/town leave`                                    | `atherystowns.town.leave`        | Leaves your current town                                                                   |
| `/town raid`                                     | `atherystowns.raid.base`         | Base town raiding command                                                                  |
| `/town raid info`                                | `atherystowns.raid.info`         | Shows current raid point information                                                       |
| `/town raid create`                              | `atherystowns.town.raid.start`   | Creates a town raid point at the current player location                                   |
| `/town raid cancel`                              | `atherystowns.town.raid.cancel`  | Cancels your active town raid spawn point                                                  |
| `/town kick <player>`                            | `atherystowns.town.kick`         | Kicks the given player from your town                                                      |
| `/town paydebt`                                  | `atherystowns.town.pay_debt`     | Pay off your town debt early                                                               |
| `/town spawn`                                    | `atherystowns.town.spawn`        | Teleports you to the spawn of your town                                                    |
| `/town setspawn`                                 | `atherystowns.town.setspawn`     | Sets the spawn of your town                                                                |
| `/town rename <name>`                            | `atherystowns.town.name`         | Sets the name of your town                                                                 |
| `/town describe <description>`                   | `atherystowns.town.description`  | Sets the description of your town. You can use colors and styles with the format code (&). |
| `/town motd <motd>`                              | `atherystowns.town.motd`         | Sets the message of the day of your town                                                   |
| `/town color <color>`                            | `atherystowns.town.color`        | Sets the color of your town.                                                               |
| `/town pvp <true/false>`                         | `atherystowns.town.pvp`          | Enables/Disables PvP Protection in your Town                                               |
| `/town deposit <amount> <currency>`              | `atherystowns.town.deposit`      | Deposits funds into the town                                                               |
| `/town withdraw <amount> <currency>`             | `atherystowns.town.withdraw`     | Withdraws funds from the town                                                              |
| `/town permit <player/town/nation> <permission>` | `atherystowns.town.permit`       | Gives an entity a permission                                                               |
| `/town revoke <player/town/nation> <permission>` | `atherystowns.town.revoke`       | Removes a permission from an entity                                                        |
| `/town role add <player> <role>`                 | `atherystowns.town.role`         | Add town role to resident                                                                  |
| `/town role revoke <player> <role>`              | `atherystowns.town.role`         | Revoke town role from resident                                                             |

## Town Admin
| Command                   | Permission                         | Description                    |
| ------------------------- | ---------------------------------- | ------------------------------ |
| `/town decrease <amount>` | `atherystowns.admin.town.decrease` | Decreases the size of the town |
| `/town increase <amount>` | `atherystowns.admin.town.increase` | Increases the size of the town |

## Nation
| Command                                            | Permission                        | Description                                                      |
| -------------------------------------------------- | --------------------------------- | ---------------------------------------------------------------- |
| `/nation`, `/n`                                    | `atherystowns.nation.base`        | Base nation command                                              |
| `/nation info <nation>`                            | `atherystowns.nation.info`        | Displays information about the nation                            |
| `/nation list`                                     | `atherystowns.nation.list`        | Lists all nations                                                |
| `/nation name <name>`                              | `atherystowns.nation.name`        | Sets the nation's description                                    |
| `/nation description <description>`                | `atherystowns.nation.description` | Set the capital for your nation                                  |
| `/nation capital <town>`                           | `atherystowns.nation.capital`     | Set the capital for your nation                                  |
| `/nation ally <nation>`                            | `atherystowns.nation.ally`        | Makes a nation allied with yours                                 |
| `/nation neutral <nation>`                         | `atherystowns.nation.neutral`     | Makes a nation neutral with yours                                |
| `/nation enemy <nation>`                           | `atherystowns.nation.enemy`       | Makes a nation enemies with yours                                |
| `/nation deposit <amount> <currency>`              | `atherystowns.nation.deposit`     | Deposits funds into the nation                                   |
| `/nation withdraw <amount> <currency>`             | `atherystowns.nation.withdraw`    | Withdraws funds from the nation                                  |
| `/nation permit <player/town/nation> <permission>` | `atherystowns.nation.permission`  | Grants a resident, town, or nation a permission with your nation |
| `/nation revoke <player/town/nation> <permission>` | `atherystowns.nation.permission`  | Revokes a permission from an entity                              |
| `/nation tax <tax>`                                | `atherystowns.nation.tax`         | Set the nation tax                                               |
| `/nation role add <player> <role>`                 | `atherystowns.nation.role`        | Add role to nation resident                                      |
| `/nation role revoke <player> <role>`              | `atherystowns.nation.role`        | Revoke role from nation resident                                 |

## Nation Admin
| Command                          | Permission                               | Description                                                          |
| -------------------------------- | ---------------------------------------- | -------------------------------------------------------------------- |
| `/nation create <name>`          | `atherystowns.nation.admin.create`       | Creates a nation                                                     |
| `/nation disband <nation>`       | `atherystowns.nation.admin.disband`      | Disbands a nation                                                    |
| `/nation add <nation> <town>`    | `atherystowns.nation.admin.add`          | Adds a town to a nation                                              |
| `/nation remove <nation> <town>` | `atherystowns.nation.admin.remove`       | Removes a town from a nation                                         |
| `/nation plot`                   | `atherystowns.nation.admin.plot`         | Displays information about the Nation Plot the player is standing in |
| `/nation claim <nation>`         | `atherystowns.town.plot.unclaim`         | Claims the current plot selection for the specified nation           |
| `/nation unclaim <nation>`       | `atherystowns.nation.admin.plot.unclaim` | Deletes the nation plot you are currently standing in                |

# Other Permissions

* `atherystowns.nation.chat` - Allows a player to use Nation Chat
* `atherystowns.town.chat` - Allows a player to use Town Chat
* `atherystowns.town.create_without_nation` - Allows a player to create a nation without a nation
* `atherystowns.town.create_without_party` - Allows a player to create a nation without being in a party