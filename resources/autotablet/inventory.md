# Inventory & Items

By default **F6** and `/autotablet` work without an item. To let players open the tablet from their inventory, register the optional `autotablet` item using the files in the resource's `install/` directory.

| Inventory | Item registration | Icon |
|---|---|---|
| ox_inventory | Add `install/ox_inventory.txt` to `ox_inventory/data/items.lua`. It calls `gs-autotablet.useTablet` and has `consume = 0`. | Copy `install/images/autotablet.png` to `ox_inventory/web/images/`. |
| qb-inventory or ps-inventory | Add `install/qb-core.txt` inside `QBShared.Items` in `qb-core/shared/items.lua`. | Copy the PNG to your inventory's `html/images/` folder. |
| Default ESX inventory | Import `install/esx.sql` once into your server database. Use the ox_inventory entry instead if that is your inventory. | Copy the PNG to your inventory HUD's item-image folder. |
| Other inventory adapters | Register `autotablet` with your inventory and use the framework's usable-item registration or the packaged client export. | Follow your inventory's item-image convention. |

Restart the server after changing the item definition. Add the tablet to a shop or hand one out using `/autotabletadmin give <player id>`. Keep `Config.Open.item.name` aligned with the registered name if you rename it.

| Access you want | Settings in `config/config.lua` |
|---|---|
| Key and command only | Set `Config.Open.item.enabled = false`. |
| Key or command while carrying the tablet | Set `Config.Open.item.required = true`. |
| Usable item only | Keep `item.enabled = true`, set `item.required = true`, and set `keybind` and `command` to `false`. |

With the item required, the server checks inventory when a player opens the tablet and when they take marketplace actions. Staff opening the admin panel via the staff command can enter without an item.
