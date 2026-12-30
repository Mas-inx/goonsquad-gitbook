# Configuration

The 1.0.1 Source Edition excludes every packaged file from Asset Escrow.

| Editable Lua file | Controls |
|---|---|
| `lift/config.lua` | Lift floors, access rules, timing, messages, interaction provider and sound |
| `lift/client/bridge.lua` | Target, notification and client job adapters |
| `showcase/config.lua` | Standalone display props, their store prompt and detection of the business script |
| `ambience.lua` | Lounge haze and optional local ambient NPCs |
| `site.lua` | The positions of base-game objects hidden on this plot |

## Interactions and notifications

`LiftConfig.Target = 'auto'` selects ox_target, then qb-target, then built-in prompts. To force a provider, use `'ox_target'`, `'qb-target'` or `'none'` for prompts. Start your selected target before the map.

`LiftConfig.Notify` supports `'auto'`, `'ox_lib'`, `'qb'`, `'esx'` or `'native'`. Auto tries ox_lib, Qbox or QBCore, ESX, then the game's notification feed.

## Lift access

Both lift stops are public by default. In `LiftConfig.Floors`, set a floor's `job` to a job name, a list of job names, or a job and minimum grade such as `{ job = 'verdant', grade = 2 }`. `nil` allows everyone. Job restrictions apply to choosing that destination and riding the lift. Configure access to stairs and other physical routes separately.

The two landing heights are tied to the geometry. You can change labels, access rules and timing without moving the landings. `LiftConfig.StartFloor` uses the floor's one-based index. Index 1 is retail (G), and index 2 is the mezzanine (1).

## Showroom and ambience

Set `ShowcaseConfig.Enabled = false` if you want the map to leave the counter empty whenever `gs_verdant` is stopped. Lounge haze is enabled by default. Ambient NPCs are disabled by default and can be enabled with the local `Ambience.peds` setting.
