# Plots
Plots are rectangular pieces of land that make up the physical space of your town. 

## Creating New Plots
New plots are created in a similar way to your town. Use `/plot select a` and `/plot select b` to select the two corners for your plot. Then, `/town claim` can be used to claim that selection for your town. The new plot must be connected to your other plots, and must be within your nation's borders.

> Tip: use /plot borders to view the borders of plots. Green means your selection is valid, while yellow means your selection is invalid.

## Deleting Plots
Simply use `/town unclaim` while in a plot.

## Plot Owners and Plot Permissions
Plots can have owners, which can be done with the `/plot grant <resident>` command. Plot ownership allows specific control on how plots function. Permissions can be controlled with `/plot permission grant <context> <permission>` and `/plot permission revoke <context> permission>`.

### List of Contexts
|Name|Description|
---|---
|Friend|Your resident friends|
|Town|Residents of your town|
|Ally|Residents of your and allied nations|
|Neutral|Residents who are neither allied or enemies with your nation|
|Enemy|Residents of your enemy nations|

### List of Permissions
|Name|Description|
---|---
|Build|Controls placement of blocks|
|Destroy|Controls breaking of blocks|
|Damage Non-Players|Controls attacking non-player entities|
|Damage Players|Controls attacking players|
|Interact Doors|Controls opening and closing doors|
|Interact Redstone|Controls activating redstone devices|
|Interact Tile Entities|Controls interacting with tile entities (chests, furnaces, hoppers, etc)|
|Spawn Entities|Controls spawning entities (spawning mobs, eggs, etc)|