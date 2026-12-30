# Inventory & Items

Register all 54 item definitions from the template for your inventory. Copy the matching PNG icons from `install/images/` into the inventory's image directory. The default item ID and PNG filename share the same stem.

| Inventory | Template | Where to place the definitions |
|---|---|---|
| ox_inventory with a framework or standalone | `install/qbox/ox_inventory_items.lua` | Paste the entries into the table in `ox_inventory/data/items.lua`. Copy icons to `ox_inventory/web/images/`. |
| qb-inventory, ps-inventory or lj-inventory | `install/qbcore/qb_core_items.lua` | Paste into `QBShared.Items` in `qb-core/shared/items.lua`. Copy icons to the active inventory's `html/images/`. |
| Default ESX | `install/esx/esx_items.sql` | Import the item rows. Use your inventory HUD's item-image directory. |
| qs, Codem, Origen, Tgiann and Core | Matching files in `install/other_inventories/` | See the provider table in the packaged `install/README.md`. |
| Built-in inventory | `Config.Inventory = 'builtin'` | The resource registers its own catalog. Open it with `/museuse`. |

Keep equipment and finished wig items unique where your inventory supports metadata. For default ESX inventory, use the in-game gift or sale action on the specific wig passport to keep the serial linked to the correct record.

## Equipment, tools and supplies

| Item ID | Label |
|---|---|
| `muse_basin` | Shell Basin |
| `muse_trunk` | Trunk Bench |
| `muse_dryer` | Bloom Dryer |
| `muse_vanity` | Reveal Vanity |
| `muse_needle` | Weaving Needle |
| `muse_comb` | Gold Comb |
| `muse_shears` | Lace Shears |
| `muse_head` | Canvas Block Head |
| `muse_hair_synthetic` | Synthetic Bundle |
| `muse_hair_straight` | Straight Bundle |
| `muse_hair_bodywave` | Body Wave Bundle |
| `muse_hair_deepwave` | Deep Wave Bundle |
| `muse_hair_kinky` | Kinky Bundle |
| `muse_hair_donor` | Donor Hair Bundle |
| `muse_band` | Glueless Band |
| `muse_cap` | Wig Cap |
| `muse_closure` | Lace Closure |
| `muse_frontal` | Lace Frontal |
| `muse_lacetint` | Lace Tint |
| `muse_toner` | Toner |
| `muse_bleach` | Bleach |
| `muse_dye_auburn` | Auburn Dye |
| `muse_dye_burgundy` | Burgundy Dye |
| `muse_dye_copper` | Copper Dye |
| `muse_dye_honey` | Honey Dye |
| `muse_dye_lavender` | Lavender Dye |
| `muse_dye_platinum` | Platinum Dye |
| `muse_dye_rose` | Rose Dye |
| `muse_dye_sapphire` | Sapphire Dye |
| `muse_shampoo` | Silk Shampoo |
| `muse_thread` | Weaving Thread |
| `muse_foam` | Setting Foam |
| `muse_wigbox` | Wig Box |

## Finished catalog

| Item ID | Label |
|---|---|
| `muse_wig_bob12` | Everyday Bob |
| `muse_wig_body22` | Body Wave Bombshell |
| `muse_wig_coil12` | Soft Coils |
| `muse_wig_fringe10` | French Bob |
| `muse_wig_afro10` | Afro Halo |
| `muse_wig_curtain20` | Curtain Bangs |
| `muse_wig_curl18` | Spiral Curls |
| `muse_wig_fringe24` | China Doll |
| `muse_wig_pony28` | Snatched Ponytail |
| `muse_wig_water24` | Water Wave |
| `muse_wig_locs24` | Goddess Locs |
| `muse_wig_braid30` | Box Braids |
| `muse_wig_couture24` | Couture Waves |
| `muse_wig_deep26` | Mermaid Deep Wave |
| `muse_wig_halfup26` | Muse Half-Up |
| `muse_wig_honey22` | Honey Melt |
| `muse_wig_kinky20` | Kinky Crown |
| `muse_wig_press14` | Sunday Press |
| `muse_wig_silk18` | Silk Press |
| `muse_wig_siren24` | Copper Siren |
| `muse_wig_sleek26` | Glass Curtain |
