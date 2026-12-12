# Inventory & Items

| Inventory | Setup |
|---|---|
| ox_inventory | Merge the entries in `install/items_ox_inventory.lua` into `ox_inventory/data/items.lua`. This is the usual Qbox setup and also works in a supported ESX stack. |
| qb-inventory, ps-inventory or lj-inventory | Merge `install/items_qb_core.lua` into the framework's shared item table, normally `qb-core/shared/items.lua`. |
| qs-inventory | Register the same IDs in the item registry used by your installation. Use the QBCore-style shipped definitions as a reference and confirm the metadata and usable-item behavior on your setup. |
| Native QBCore or ESX inventory | For QBCore, use the QBCore-style definitions. For database-backed ESX, import the item statements from `install/esx.sql` after checking that the columns match your schema. |

Merge the entries into the existing item table. For ESX with ox_inventory, use the ox_inventory Lua snippet for items and the SQL job statements only if you need the job fallback.

Copy **all 19 PNGs** from `install/images/` into your inventory's image directory, then restart the inventory and Verdant. The optional PowerShell and Bash helpers in `install/` accept an explicit destination.

| Purpose | Required IDs |
|---|---|
| Supplies | `verdant_seeds`, `verdant_water`, `verdant_nutrients`, `verdant_bags` |
| Harvest and processing | `verdant_wet_bud`, `verdant_dry_bud`, `verdant_trimmed_bud` |
| Sale and consumption | `verdant_pouch`, `verdant_preroll`, `verdant_joint` |
| Rolling and smoking tools | `verdant_papers`, `verdant_filters`, `verdant_grinder`, `verdant_lighter` |
| Placeable machines | `verdant_growstation`, `verdant_dryrack`, `verdant_cureshelf`, `verdant_trimmer`, `verdant_packager` |

Use a machine from inventory to enter placement mode. Use rolling papers to start rolling, or a joint or pre-roll to smoke. The script registers those uses through the active framework.

With metadata enabled, items retain their strain and quality and a pouch defaults to three rolls. Inventories without metadata use the default strain and fallback quality. Rolling on those inventories consumes a full pouch per joint. Keep custom item IDs in sync across `config/items.lua`, your inventory and the matching image assets.
