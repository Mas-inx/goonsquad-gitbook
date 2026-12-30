# Configuration

Edit `config.lua` for shared gameplay and adapter settings. Keep webhook URLs in the server-only `server/config.lua`.

| Setting | Purpose |
|---|---|
| `Config.Framework` | `auto`, `qbox`, `qb`, `esx` or `standalone`. |
| `Config.Inventory` | `auto`, `ox`, `qb`, `ps`, `qs`, `lj`, `codem`, `origen`, `tgiann`, `core`, `esx` or `builtin`. |
| `Config.Target` | `auto`, `ox`, `qb` or `none` for built-in prompts. |
| `Config.Locale` and `Config.UiVolume` | Default language and UI volume. Players can override them using commands. |
| `Config.FemaleOnly` and `Config.FemaleModels` | By default, career access is limited to `mp_f_freemode_01`. |
| `Config.Shops` | Shop locations, map blips and optional map-dependent locations. |
| `Config.SharedEquipment` and `Config.Equipment` | Station access, range and automatic packing. |
| `Config.Craft` and `Config.Grades` | Project limits, scoring, accessibility options and quality grades. |
| `Config.Hype`, `Config.Street` and `Config.Orders` | Street reactions, buyer demand and orders. |
| `Config.Wear`, `Config.Stash` and `Config.Repair` | Wear persistence, condition, storage and repair. Set `Config.Stash.police.enabled = false` to disable search interactions. |
| `Config.Runway` | Venue, show rank, cooldown, capacity and bidding. |
| `data/bags.lua` and `data/materials.lua` | Bag designs, recipes, material names and pricing. |

Use `locales/HOW_TO_TRANSLATE.md` to add translations. Leave the station and model measurements in `data/` aligned with the streamed assets.
