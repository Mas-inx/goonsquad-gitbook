# Inventory & Items

Register the six default items below when using an external inventory. The names must match `Config.Items` in `config/platform.lua`.

| Item ID | Command key | Display name | Icon in `install/images/` | In-game use |
|---|---|---|---|---|
| `bb_hoop` | `hoop` | Portable Hoop | `item_hoop.png` | Deploy a folding hoop. The script handles packing it up and returning the item. |
| `bb_ball` | `ball` | Basketball | `item_ball.png` | Start or stop free dribbling away from a court when enabled. |
| `bb_jersey` | `jersey` | Team Jersey | `item_jersey.png` | Toggle a jersey using the player’s team colors or the item’s configured colors. |
| `bb_drink` | `drink` | Sports Drink | `item_drink.png` | Consume one drink to restore and briefly boost stamina. |
| `bb_ticket` | `ticket` | Match Ticket | `item_ticket.png` | Open the city scoreboard. A ticket is consumed on first admission to a ticketed pro game. |
| `bb_permit` | `permit` | Court Permit | `item_permit.png` | Open the designer. By default a permit is consumed when a new court is created. |

## Register for your inventory

| Inventory | What to add | Where to put the icons |
|---|---|---|
| ox_inventory | Merge `install/items/ox_inventory.lua` into the table in `ox_inventory/data/items.lua`. Keep `consume = 0` on all six items. | `ox_inventory/web/images/` |
| qb-inventory, ps-inventory and lj-inventory | Merge `install/items/qb-core.lua` into `qb-core/shared/items.lua` or the active QBCore-compatible shared item table. Keep `useable = true` and the portable hoop `unique = true`. | The active inventory’s `html/images/` directory. |
| qs-inventory | Merge `install/items/qs-inventory.lua` into its active shared item table. Keep `useable = true` and the portable hoop `unique = true`. | The active inventory’s `html/images/` directory. |
| Native ESX | Import `install/items/esx.sql` into the framework database after checking that its `items` columns match your schema. | No icon registration is required for the stock SQL item table. |
| Built-in inventory | GS Basketball stores the items itself. Grant them with `/bbgive <server-id> <key> [count]` and use them with `/bbitem <key>`. | None required. |
| Custom inventory | Add the same six items to your inventory, connect the methods in `bridge/inventory/custom.lua`, and set `Config.Bridge.inventory = 'custom'`. | Use the image directory required by your inventory. |

Copy the entries into the existing item table and keep a single definition per item ID. The selected bridge registers item use at startup. For ox_inventory the hoop entry keeps `stack = false` and all definitions keep `consume = 0` so the script can handle the item lifecycle. If you rename an item, update `Config.Items` and its registration together.

## Grant, sell and test

The snippets register usable item definitions. Add the hoop, ball, jersey, drink or permit to your shop separately if you want them sold there. The resource sells tickets for eligible matches through `/bbticket` when ticket selling is enabled.

Use `/bbgive <server-id> hoop 1` and `/bbgive <server-id> ball 1` to verify a fresh installation as an admin. Test deploying the hoop, packing it away and receiving it back. Then use the basketball, jersey and drink. Check that the drink is the only one of those three that is consumed. For the permit and ticket, test creating a court and joining a ticketed game.

See [Installation](installation.md) for dependencies and startup order.
