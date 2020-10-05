If you are permitted to do so by your mayor ( the `atherystowns.town.raid.start` permission ), you may create a "town raid".

A town raid is a short-lived spawn point. It is intended to be used in the vicinity of other towns as a temporary respawn point for town members who take part in PvP against other towns. When you create a raid point, an entity will appear with a visible health bar. If the entity is killed, the town raid is disbanded and the temporary spawn point disappears. The raid point also has a timer, which upon expiring, will also remove the temporary spawn point. With each respawn, the town raid point will also suffer some damage.

## Commands & Permissions

| Command                                          | Permission                       | Description                                                                                |
| ------------------------------------------------ | -------------------------------- | ------------------------------------------------------------------------------------------ |
| `/town raid`                                     | `atherystowns.raid.base`         | Base town raiding command                                                                  |
| `/town raid info`                                | `atherystowns.raid.info`         | Shows current raid point information                                                       |
| `/town raid create`                              | `atherystowns.town.raid.start`   | Creates a town raid point at the current player location                                   |
| `/town raid cancel`                              | `atherystowns.town.raid.cancel`  | Cancels your active town raid spawn point                                                  |

## Configuration

```python
raid {
    # How far the boss bar for the raid point should be visible
    town-raid-boss-bar-distance=20
    # How long town members must wait between creating new town raid points
    town-raid-cooldown="1m"
    # Cost of creating a raid point
    town-raid-cost=500.0
    # How much damage to inflict upon the raid point per town member respawn
    town-raid-damage-per-spawn=50
    # Minimum allowed distance between different raid points
    town-raid-distance-between-points=150
    # How long the town raid point lasts for
    town-raid-duration="1m"
    # Health of the raid point
    town-raid-health=500.0
    # Max distance from the town where a raid point can be created
    town-raid-max-creation-distance=500
    # Minimum distance from the town where a raid point can be created
    town-raid-min-creation-distance=20
    # The skin UUID for the entity that is spawned to represent the raid point
    town-raid-skin-uuid="b1759db2-3b7f-4d5d-9155-70aca6e94cba"
    # Radius of possible spawn locations
    town-raid-spawn-radius=450
}
```