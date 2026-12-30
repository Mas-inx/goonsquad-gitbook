# Configuration

The 1.0.1 Source Edition excludes every packaged file from Asset Escrow.

The escrowed edition keeps `config/*.lua`, the framework, inventory, target and notification adapters in `bridge/`, and the Lua setup snippets in `install/` editable through Asset Escrow.

| File | Controls |
|---|---|
| `config/config.lua` | Adapter selection, currency, interaction distance, debug logs and sounds |
| `config/job.lua` | Job name, payroll grades, permissions, boss menu and society account |
| `config/items.lua` | Item IDs, pouch uses and grinder/lighter requirements |
| `config/strains.lua` | Strain IDs, labels, growth and yield modifiers, and in-game effect |
| `config/venue.lua` | World origin, rotation and map blip |
| `config/building.lua` | Basement rooms, door clearances, machine limits, prices, placement controls and starter layout |
| `config/growing.lua` | Growth timing, care, yield and offline progression |
| `config/processing.lua` | Drying, optional curing, trimming and packaging recipes and timings |
| `config/shop.lua` | Products, tabs, grade-based quality pricing, payment methods, shop props and screen ranges |
| `config/supplies.lua` | Catalog, payment methods, delivery time, crate and order limits |
| `config/smoking.lua` | Rolling props, smoking animations, particle effects, puff timing, HUD behavior and in-game strain effects |
| `config/access.lua` | Staff door hinges, job permissions and optional admin ACE |
| `config/curtains.lua` | VIP curtain windows, positions, animation and interaction |
| `config/locale.lua` | Script notification strings |

## Integration settings

- `Config.Framework` accepts `auto`, `qbox`, `qbcore` or `esx`.
- `Config.Inventory` accepts `auto`, `ox_inventory`, `qb-inventory`, `ps-inventory`, `lj-inventory`, `qs-inventory` or `framework`. The native inventory adapter covers QBCore and ESX.
- `Config.Target` accepts `auto`, `ox_target`, `qb-target` or `none` for built-in prompts.
- `Config.Notify` defaults to `nui`. The other options are `auto`, `ox_lib` and `framework`.

Start the selected providers first and restart Verdant after switching adapters. Confirm the active framework and inventory in the startup log.

## Staff permissions

| Grade | Default access |
|---|---|
| 0 · Grower | Grow, process, collect supply deliveries and use the two basement staff doors |
| 1 · Budtender | Also stock the shop and order supplies with personal funds |
| 2 · Manager | Also use the society account for supplies, buy and manage equipment, and open the office doors |
| 3 · Owner | Also use the boss menu with the framework's boss flag |

Set `Access.Enabled = false` if your door-lock resource will manage the four staff doors. Use each door's `model` and its venue-space hinge in `Access.Doors`. The script converts each hinge to world coordinates using the origin and rotation in `config/venue.lua`.

By default, staff doors follow the job permissions. To grant specific admins access, set `Access.AdminAce = 'verdant.doors.admin'` and add the ACE to your intended group in `server.cfg`.

```cfg
add_ace group.admin verdant.doors.admin allow
```

The ACE grants door access only. For additional override groups or accounts, use `Access.AdminAces` or `Access.Owners` in `config/access.lua`. Production, purchasing and the boss menu keep their own job permissions.

Locked staff doors show a localized hint to nearby players who lack access. Set `hint = false` on an entry to keep it quiet. The concealed office panel has this setting by default. With `Config.Debug` enabled, the client console also logs the door's required job permission.

## Venue coordinates

The origin is on the retail floor and the basement is at local `z = -4.5`. Placement rooms, interaction points and door hinges use this local frame. Relocating to a different interior also requires aligning the room geometry, door models and all storefront and staff interaction points.
