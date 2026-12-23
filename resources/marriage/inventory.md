# Inventory & Items

Register the three ring items from `install/items.lua`. Copy the matching PNGs from `install/images/`.

| Item name | Label | Icon | Default in-game price |
|---|---|---|---:|
| `gsm_ring_t1` | Silver Band | `gsm_ring_t1.png` | $2,500 |
| `gsm_ring_t2` | Gold and Diamond Ring | `gsm_ring_t2.png` | $18,000 |
| `gsm_ring_t3` | Platinum Halo Ring | `gsm_ring_t3.png` | $250,000 |

| Inventory | Item setup |
|---|---|
| ox_inventory | Copy the entries inside the `ox` table to `ox_inventory/data/items.lua`. Copy the PNGs to `ox_inventory/web/images/`. |
| QBCore inventories | Copy the entries inside the `qb` table to the shared items table in `qb-core/shared/items.lua`. Copy the PNGs to your inventory's item-image folder. |
| qs-inventory | Use the `qb` entries as the template and register them where your installed inventory reads its shared items. Copy the PNGs to its item-image folder. |
| Default ESX inventory | Run the SQL in the `esx` block once against your items table. Add the PNGs to the inventory HUD's item-image folder. On ESX servers using ox_inventory, use the ox_inventory entries. |
| Built-in ring storage | Set `Config.Inventory = 'none'`. The resource stores rings in the character profile and players propose from the menu. |

Restart the inventory and GS Marriage after registering items. The configured ring item is consumed when the proposal is accepted. Wedding rings can be selected in the planner. Invitations and cake are handled in-game and require no additional item definitions.
