# Placeholders

To use these placeholders, you must have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed.

## Player Status
These placeholders return the current status of the player regarding cooldowns and teleportation timers.

| Placeholder | Description | Output |
| :--- | :--- | :--- |
| `%wildrtp_player_is_cooldown%` | Checks if the player is currently on cooldown. | `true` / `false` |
| `%wildrtp_player_is_movetimer%` | Checks if the player is currently inside a movement timer (waiting to teleport). | `true` / `false` |

## World Configuration
These placeholders allow you to display configuration values for specific worlds.

**Note:** Replace `<world>` with the actual name of the world (e.g., `world`, `world_nether`, `mining_world`).

| Placeholder | Description | Output Example |
| :--- | :--- | :--- |
| `%wildrtp_world_max_<world>%` | The **maximum** teleport radius configured for that world. | `5000` |
| `%wildrtp_world_min_<world>%` | The **minimum** teleport radius configured for that world. | `100` |
| `%wildrtp_world_center_x_<world>%` | The **X coordinate** of the center point. | `0` |
| `%wildrtp_world_center_z_<world>%` | The **Z coordinate** of the center point. | `0` |
| `%wildrtp_world_shape_<world>%` | The generation shape used for that world. | `CIRCLE` / `SQUARE` |
| `%wildrtp_world_tp_in_other_world_<world>%` | Returns the target world name if redirects are enabled, or `false`. | `world_nether` / `false` |

### Examples
*   `%wildrtp_world_max_world_nether%` &rarr; Returns the max radius for the nether.
*   `%wildrtp_world_shape_resource_world%` &rarr; Returns the shape for the resource world.