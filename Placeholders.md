# Placeholders

## Internal Placeholders
These placeholders are handled internally by the plugin and do not require any additional dependencies. They are specific to certain messages in your `lang` files.

### Teleport Completion
*Available only in `chat.end`, `titles.end.title`, and `titles.end.sub`.*

| Placeholder | Description | Output Example |
| :--- | :--- | :--- |
| `%tries%` | The number of attempts made to find a safe location. | `3` |
| `%x%` | The X coordinate of the teleport destination. | `1250` |
| `%y%` | The Y coordinate of the teleport destination. | `64` |
| `%z%` | The Z coordinate of the teleport destination. | `-840` |
| `%world%` | The name of the world the player landed in. | `world` |
| `%position%` | A formatted string of the X, Y, and Z coordinates. | `1250, 64, -840` |

### Movement Timer
*Available only in `movetimer.remaining`.*

| Placeholder | Description | Output Example |
| :--- | :--- | :--- |
| `%time%` | The remaining seconds before the teleport occurs. | `5` |

---

## External Placeholders (PlaceholderAPI)
To use these placeholders, you must have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed.
**Note:** Replace `<world>` with the actual world name (e.g., `world_nether`).

### Player Status
These placeholders return the current status of the player regarding cooldowns and teleportation timers.

| Placeholder | Description | Output |
| :--- | :--- | :--- |
| `%wildrtp_player_is_cooldown%` | Checks if the player is currently on cooldown. | `true` / `false` |
| `%wildrtp_player_is_movetimer%` | Checks if the player is currently inside a movement timer. | `true` / `false` |
| `%wildrtp_player_cooldown_time%` | Remaining cooldown time for a player in his current world. | `10` / `9` / `...` |
| `%wildrtp_player_cooldown_<world>%` | Remaining cooldown time for a player in a world (per world cooldowns). | `10` / `9` / `...` |

### World Configuration
These placeholders display configuration values for specific worlds.  

| Placeholder | Description | Output Example |
| :--- | :--- | :--- |
| `%wildrtp_world_max_<world>%` | The **maximum** teleport radius for that world. | `5000` |
| `%wildrtp_world_min_<world>%` | The **minimum** teleport radius for that world. | `100` |
| `%wildrtp_world_center_x_<world>%` | The **X coordinate** of the center point. | `0` |
| `%wildrtp_world_center_z_<world>%` | The **Z coordinate** of the center point. | `0` |
| `%wildrtp_world_shape_<world>%` | The generation shape (e.g., CIRCLE or SQUARE). | `CIRCLE` |
| `%wildrtp_world_tp_in_other_world_<world>%` | Returns the target world name or `false`. | `world_nether` |
| `%wildrtp_world_cooldown_time_<world>%` | Returns the cooldown time of the world. | `30` |
| `%wildrtp_world_movetimer_time_<world>%` | Returns the movetimer time of the world. | `5` |

### Examples
*   `%wildrtp_world_max_world_nether%` &rarr; Returns the max radius for the nether.
*   `%wildrtp_world_shape_resource_world%` &rarr; Returns the shape for the resource world.