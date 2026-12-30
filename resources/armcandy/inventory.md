# Inventory & Items

Register all 46 item definitions from the template for your inventory. Copy the matching PNG icons from `install/images/` into the inventory's image directory. The default item ID and PNG filename share the same stem.

| Inventory | Template | Where to place the definitions |
|---|---|---|
| ox_inventory with a framework or standalone | `install/qbox/ox_inventory_items.lua` | Paste the entries into the table in `ox_inventory/data/items.lua`. Copy icons to `ox_inventory/web/images/`. |
| qb-inventory, ps-inventory or lj-inventory | `install/qbcore/qb_core_items.lua` | Paste into `QBShared.Items` in `qb-core/shared/items.lua`. Copy icons to the active inventory's `html/images/`. |
| Default ESX | `install/esx/esx_items.sql` | Import the item rows. Use your inventory HUD's item-image directory. |
| qs, Codem, Origen, Tgiann and Core | Matching files in `install/other_inventories/` | See the provider table in the packaged `install/README.md`. |
| Built-in inventory | `Config.Inventory = 'builtin'` | The resource registers its own catalog. Open it with `/acinv`. |

Keep equipment and finished bag items unique where your inventory supports metadata. For default ESX inventory, use the in-game gift or sale action on the specific bag card to keep the serial linked to the correct record.

## Equipment, tools and supplies

| Item ID | Label |
|---|---|
| `candy_leather_canvas` | Canvas Roll |
| `candy_leather_pebbled` | Pebbled Leather |
| `candy_leather_satin` | Satin Cloth |
| `candy_leather_suede` | Suede |
| `candy_leather_lambskin` | Lambskin |
| `candy_leather_pearl` | Pearl Leather |
| `candy_lining_cotton` | Cotton Lining |
| `candy_lining_satin` | Satin Lining |
| `candy_lining_velvet` | Velvet Lining |
| `candy_hw_clasp` | Petal Clasp |
| `candy_plating_salts` | Plating Salts |
| `candy_hw_wristring` | Wrist Ring |
| `candy_hw_brass` | Brass Fittings |
| `candy_hw_pearls` | Pearl Strand |
| `candy_hw_goldring` | Gold Ring Handle |
| `candy_hw_endcaps` | Gold End Caps |
| `candy_hw_frame` | Gold Frame |
| `candy_thread` | Waxed Thread |
| `candy_thread_gold` | Gold Thread |
| `candy_glue` | Leather Glue |
| `candy_board` | Stiffening Board |
| `candy_edgepaint` | Edge Paint |
| `candy_dye` | Leather Dye |
| `candy_foil` | Gold Foil |
| `candy_repairkit` | Restoration Kit |
| `candy_card` | Gift Card |
| `candy_dustbag` | Dust Bag |
| `candy_giftbox` | Gift Box |
| `candy_foilpress` | Foil Press |
| `candy_trunk` | Atelier Trunk |
| `candy_press` | Cutting Press |
| `candy_plating` | Plating Station |
| `candy_sewing` | Sewing Machine |
| `candy_boxed` | Gift Boxed Bag |

## Finished catalog

| Item ID | Label |
|---|---|
| `candy_bag_avenue` | Avenue |
| `candy_bag_crescent` | Crescent |
| `candy_bag_dewdrop` | Dewdrop |
| `candy_bag_halo` | Halo |
| `candy_bag_opera` | Opera |
| `candy_bag_petal` | Petal |
| `candy_bag_cloud` | Cloud |
| `candy_bag_atelier` | Atelier |
| `candy_bag_stroll` | Stroll |
| `candy_bag_bonbon` | Bonbon |
| `candy_bag_soiree` | Soiree |
| `candy_bag_voyage` | Voyage |
