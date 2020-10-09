## Town & Nation Roles

In the AtherysTowns config, there is the ability to configure Town and Nation roles. AtherysTowns depends on a permission management plugin being present for these roles to work. We recommend the LuckPerms plugin. 

There are 2 roles configurations, one for town roles and one for nation roles. They are found under `town.roles` and `nation.roles` respectively. You can find the examples of these in the [Example Configuration](https://github.com/Atherys-Horizons/AtherysTowns/wiki/Configuration). Each role is a group of permissions that are bundled together under a common name. There are differences between nation roles and town roles in terms of which permissions can be assigned to which roles. There are permissions that are intended for nation roles, and permissions that are intended for town roles. 

* **Town Roles** have **Town Permissions** and **World Permissions**
* **Nation Roles** have only **Nation Permissions**.

> ⚠️ _The `roles` configurations in the config are ONLY meant to initialize the permission groups with your permission management plugin. If you modify the configured roles after they have already been created, nothing will happen, and they will not be updated. To update them, please refer to your permission management plugin on how to update permission group permissions._

> ⚠️ _Permissions not listed here are not subject to the towns role system and should be added manually as part of other permission groups_

### World Permissions
World permissions are related to actions that the player can take in Minecraft. Breaking blocks, placing blocks, interacting with redstone, tile entities and others. These can also be used with the `/plot permission` commands to allow or deny specific players or player groups access to a plot. Here is a list of all world permissions:

|Permission|Description|
|---|---|
|`atherystowns.world.build`|Ability to place blocks|
|`atherystowns.world.destroy`|Ability to destroying blocks|
|`atherystowns.world.damage.nonplayers`|Ability to damage non-player entities|
|`atherystowns.world.damage.players`|Ability to damage other players|
|`atherystowns.world.interact.doors`|Ability to interact with doors|
|`atherystowns.world.interact.redstone`|Ability to interact with redstone|
|`atherystowns.world.interact.tile`|Ability to interact with tile entities ( Chests, Furnaces, etc. )|
|`atherystowns.world.interact.entities`|Ability to interact with entities ( milking a cow, shearing a sheep, etc. )|
|`atherystowns.world.spawn.entities`|Ability to spawn entities|

### Town Permissions

Town permissions are defined as any action that a player might take in the context of the town they are a member of. This is taken to mean the `/town` and `/plot` commands a player has access to. These permissions are, in fact, a subset of the `/town` and `/plot` command permissions. Here they are listed:

|Permission|Description|
|---|---|
|`atherystowns.town.chat`|Use town chat|
|`atherystowns.town.leader`|Transfer town leadership|
|`atherystowns.town.pvp`|Set town pvp|
|`atherystowns.town.setspawn`|Set town spawn|
|`atherystowns.town.joinable`|Set town as joinable|
|`atherystowns.town.color`|Set the town color|
|`atherystowns.town.motd`|Set the town motd|
|`atherystowns.town.description`|Set the town description|
|`atherystowns.town.name`|Set the town name|
|`atherystowns.town.nation`|Join your town to a nation|
|`atherystowns.town.create_without_nation`|Create a town without a nation|
|`atherystowns.town.create_without_party`|Create a town without a party|
|`atherystowns.town.deposit`|Deposit money into the town bank|
|`atherystowns.town.withdraw`|Withdraw money from the town bank|
|`atherystowns.town.permission`|Change permissions of other residents in the town context|
|`atherystowns.town.role`|Change roles of other residents in the town context|
|`atherystowns.plot.unclaim`|Unclaim a plot|
|`atherystowns.plot.claim`|Claim a plot|
|`atherystowns.plot.rename`|Rename a plot|
|`atherystowns.plot.grant`|Grant a plot to a town resident|
|`atherystowns.town.kick`|Kick someone from the town|
|`atherystowns.town.invite`|Invite someone to the town|
|`atherystowns.town.ruin`|Destroy the town|
|`atherystowns.town.paydebt`|Pay the town's tax debt from the town bank|
|`atherystowns.town.raid.start`|Start a new town raid|
|`atherystowns.town.raid.cancel`|Cancel the existing town raid|


### Nation Permissions

Nation permissions are defined as any action that a player might take in the context of the nation their town is a member of. This is taken to mean the `/nation` commands a player has access to. These permissions are, in fact, a subset of the `/nation` command permissions. Here they are listed:

|Permission|Description|
|---|---|
|`atherystowns.nation.chat`|Use nation chat|
|`atherystowns.nation.leader`|Transfer nation leadership|
|`atherystowns.nation.joinable`|Set nation as joinable|
|`atherystowns.nation.add_ally`|Set a nation as an ally|
|`atherystowns.nation.add_neutral`|Set a nation as neutral|
|`atherystowns.nation.add_enemy`|Set a nation as an enemy|
|`atherystowns.nation.description`|Set the nation description|
|`atherystowns.nation.name`|Set the nation name|
|`atherystowns.nation.tax`|Set the nation tax|
|`atherystowns.nation.invite`|Invite a town to your nation|
|`atherystowns.nation.kick`|Kick a town from the nation|
|`atherystowns.nation.deposit`|Deposit currency into the nation bank|
|`atherystowns.nation.withdraw`|Withdraw currency from the nation bank|
|`atherystowns.nation.permission`|Change permissions of other residents in the nation context|
|`atherystowns.nation.role`|Change nation roles of other residents in the nation context|
|`atherystowns.nation.capital`|Change the nation capital|
