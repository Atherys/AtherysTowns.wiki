## Resident
| Command                       | Permission                             | Description                                              |
| ----------------------------- | -------------------------------------- | -------------------------------------------------------- |
| `/resident`, `/res`           | `atherystowns.resident.base`           | Base resident command                                    |
| `/resident info <player>`     | `atherystowns.resident.info`           | Displays information about a resident                    |
| `/resident friend <player>`   | `atherystowns.resident.friend`         | Adds a player as a friend                                |
| `/resident unfriend <player>` | `atherystowns.resident.unfriend`       | Removes a player as a friend                             |
| `/plot permission`            | `atherystowns.plot.modify_permissions` | Base plot command                                        |
| `/plot permission info`       | `atherystowns.plot.permission.info`    | Lists all permissions for each group in the current plot |
| `/plot permission list`       | `atherystowns.plot.permission.list`    | Lists all world permissions                              |
| `/plot permission grant`      | `atherystowns.plot.permission.grant`   | Grant permission to plot group                           |
| `/plot permission revoke`     | `atherystowns.plot.permission.revoke`  | Revoke permission from plot group                        |

## Plot
| Command                     | Permission                      | Description                                            |
| --------------------------- | ------------------------------- | ------------------------------------------------------ |
| `/plot`, `/p`               | `atherystowns.plot.base`        | Base plot command                                      |
| `/plot info`, `/plot here`  | `atherystowns.plot.info`        | Displays information about the plot you're standing on |
| `/plot select A`            | N/A                             | Selects corner A for plot manipulation                 |
| `/plot select B`            | N/A                             | Selects corner B for plot manipulation                 |
| `/plot select clear`        | N/A                             | Clears your currently selected points                  |
| `/plot border <true/false>` | `atherystowns.plot.border`      | Displays outline for town plots                        |
| `/plot rename <new name>`   | `atherystowns.town.plot.rename` | Renames the plot at your location                      |
| `/plot grant <player>`      | `atherystowns.town.plot.grant`  | Grants the player the plot you're standing on          |

## Town
| Command                                          | Permission                       | Description                       |
| ------------------------------------------------ | -------------------------------- | --------------------------------- |
| `/town`, `/t`                                    | `atherystowns.town.base`         | Base town command                 |
| `/town info <town>`                              | `atherystowns.town.info`         | Displays information about a town |
| `/town create <name>`                            | `atherystowns.town.create`       | Creates a town                    |
| `/town ruin`                                     | `atherystowns.town.ruin`         | Deletes your town                 |
| `/town claim`                                    | `atherystowns.town.plot.claim`   | Claims a plot in the town         |
| `/town unclaim`, `/town abandon`                 | `atherystowns.town.plot.unclaim` | Unclaims a plot from your town    |
| `/town join <town>`                              | `atherystowns.town.join`         | Joins a town                      |
| `/town invite <player>`                          | `atherystowns.town.invite`       | Invites a player to your town     |
| `/town leave`                                    | `atherystowns.town.leave`        | Leaves your current town          |
| `/town raid`                                     | ``                               |                                   |
| `/town raid info`                                | ``                               |                                   |
| `/town raid create`                              | ``                               |                                   |
| `/town raid cancel`                              | ``                               |                                   |
| `/town kick <player>`                            | ``                               |                                   |
| `/town paydebt`                                  | ``                               |                                   |
| `/town spawn`                                    | ``                               |                                   |
| `/town setspawn`                                 | ``                               |                                   |
| `/town rename <name>`                            | ``                               |                                   |
| `/town describe <description>`                   | ``                               |                                   |
| `/town motd <motd>`                              | ``                               |                                   |
| `/town color <color>`                            | ``                               |                                   |
| `/town pvp <true/false>`                         | ``                               |                                   |
| `/town deposit <amount> <currency>`              | ``                               |                                   |
| `/town withdraw <amount> <currency>`             | ``                               |                                   |
| `/town permit <player/town/nation> <permission>` | ``                               |                                   |
| `/town revoke <player/town/nation> <permission>` | ``                               |                                   |
| `/town role add <player> <role>`                 | ``                               |                                   |
| `/town role revoke <player> <role>`              | ``                               |                                   |

## Town Admin
| Command                   | Permission | Description |
| ------------------------- | ---------- | ----------- |
| `/town decrease <amount>` | ``         |             |
| `/town increase <amount>` | ``         |             |


## Nation
| Command                                            | Permission | Description |
| -------------------------------------------------- | ---------- | ----------- |
| `/nation`, `/n`                                    | ``         |             |
| `/nation info <nation>`                            | ``         |             |
| `/nation list`                                     | ``         |             |
| `/nation here`                                     | ``         |             |
| `/nation name <name>`                              | ``         |             |
| `/nation description <description>`                | ``         |             |
| `/nation capital <town>`                           | ``         |             |
| `/nation ally <nation>`                            | ``         |             |
| `/nation neutral <nation>`                         | ``         |             |
| `/nation enemy <nation>`                           | ``         |             |
| `/nation deposit <amount> <currency>`              | ``         |             |
| `/nation withdraw <amount> <currency>`             | ``         |             |
| `/nation permit <player/town/nation> <permission>` | ``         |             |
| `/nation revoke <player/town/nation> <permission>` | ``         |             |
| `/nation tax <tax>`                                | ``         |             |
| `/nation role add <player> <role>`                 | ``         |             |
| `/nation role revoke <player> <role>`              | ``         |             |

## Nation Admin
| Command                    | Permission | Description |
| -------------------------- | ---------- | ----------- |
| `/nation create <name>`    | ``         |             |
| `/nation disband <nation>` | ``         |             |
| `/nation add <town>`       | ``         |             |
| `/nation remove <town>`    | ``         |             |