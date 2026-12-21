# Installation

1. Install the resource under its original name, `gs-sole-lab`. Keep the complete `stream/`, `web/` and `locales/` folders.
2. Enable OneSync. For the escrowed edition, use a server license key with the asset entitlement.
3. Start your framework, inventory and any optional adapters before Sole Lab. Start `ox_lib` before Sole Lab in every setup.

```cfg
ensure ox_lib
ensure gs-sole-lab
```

In an integrated setup, also start your framework and inventory in their standard order before `gs-sole-lab`. Start `oxmysql` before Sole Lab if using SQL storage.

## Source Edition

Install the source package as `gs-sole-lab`. Enable OneSync and start ox_lib before it. When switching an existing server to this edition, back up the configuration and player data, replace the resource folder and merge your settings into the new copy. Restore `storage/data.json` if your server uses JSON, or keep the same SQL database and storage settings. The NUI runs from the included editable files. See `LICENSE.txt` for the personal-use terms.

## Items and images

Register all 25 entries in `install/items.lua` for an external inventory. With `ox_inventory`, add the rows between the copy markers to the returned table in `ox_inventory/data/items.lua`, then copy `inventory/*.png` to `ox_inventory/web/images/`. For other inventories, register the same names in your inventory's item format and keep equipment and finished pairs non-stacking where supported.

Qbox, QBCore and ESX register the four equipment use callbacks through their framework. If running standalone with `ox_inventory`, wire each equipment item to its server export as shown below.

```lua
['sole_bench'] = {
    label = 'Restoration Workbench',
    weight = 25000,
    stack = false,
    close = true,
    server = { export = 'gs-sole-lab.sole_bench' },
},
```

Repeat with `sole_customizer`, `sole_washer` and `sole_dryer`. With the built-in bag, skip external item registration and place equipment with `/soleuse <item>`.

## Supplier and storage

The supplier starts at `vec4(-17.163, -85.581, 56.10, 160.0)`, behind the counter of the optional Sole City map. If you use the base-game map there, set `Config.Shops.supplier.coords` to an accessible location. The machines and their animations ship with Sole Lab.

SQL creates `gs_sole_players`, `gs_sole_placements` and `gs_sole_meta` automatically. JSON mode writes `storage/data.json`. Keep `storage/` writable and back up active data before replacing the resource or changing the storage backend.

Restart the server and reconnect after installing the items and streamed models. Visit the supplier, place equipment, then test a custom batch, a cleaning order and an NPC sale. See [Usage](usage.md) for the full sequence.
