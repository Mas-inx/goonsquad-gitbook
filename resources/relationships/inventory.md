# Inventory & Items

Use the matching block in `install/items.lua`. Copy only the item entries or SQL statements for your inventory. The file is a reference and is not executed by the resource.

| Inventory | Block | Where to register |
|---|---|---|
| ox_inventory | `local ox` | Merge the entries into `ox_inventory/data/items.lua`. |
| qb-inventory | `local qb` | Merge the entries into your framework's shared item table, commonly `qb-core/shared/items.lua`. |
| qs-inventory | `local qb` | Use the entries as the starting point for the active item registry in your installation. |
| ESX built-in inventory | `local esx` | Import the SQL statements inside the block after checking that the columns match your items table. Use the Ox block if ESX uses ox_inventory. |

Copy the seven PNG files from `install/images/` to your active inventory's image directory. Restart the inventory and GS Relationships after registering the items.

| Item ID | Use |
|---|---|
| `gsl_band` | Wristband. Required to open the band only if `Config.Band.needItem = true`. |
| `gsl_bouquet_coral` | Coral roses |
| `gsl_bouquet_bridal` | Bridal bouquet |
| `gsl_bouquet_wild` | Wild flowers |
| `gsl_rose` | Single rose |
| `gsl_chocolates` | Heart chocolates |
| `gsl_teddy` | Teddy |

With an inventory, players can buy items at the florist, then use a gift item to write a card and offer it to someone nearby. The recipient can find accepted gifts on the band. Courier orders go to the partner's gift shelf and support offline delivery. For courier-only play, use `Config.Inventory = 'none'` and leave `Config.Band.needItem = false`.
