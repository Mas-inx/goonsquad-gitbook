# Installation

## 1. Start the dependencies

Install the [Verdant Map](../verdant-map/installation.md) (`gs-verdant-map`) and configure oxmysql with your server database. Enable OneSync. Start your chosen framework, active inventory and optional target provider before the script.

This example uses Qbox, ox_inventory and ox_target. Use your framework's usual dependency order in the corresponding part of your server configuration.

```cfg
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure ox_inventory
ensure ox_target
ensure gs-verdant-map
ensure gs_verdant
```

Place `gs_verdant` under your server's resources directory. With QBCore, use `qb-core` and your active inventory. With ESX, use `es_extended` and either its built-in inventory or a supported adapter. You can omit the target provider and use E/G prompts. Verdant itself can use its built-in notifications. The rest of your stack may still require ox_lib.

The map provides the interior, lift and door models. When the script runs, its interactive storefront replaces the map's display props. Use the exact resource names in the example for that handoff.

## 2. Register items and jobs

Register all 19 items using the matching snippet and install the icons. Follow [Inventory & Items](inventory.md) before starting the script.

Verdant attempts to register its `verdant` job on startup with `Job.Register = true`. If your framework declines to register it, merge its job entry from `install/jobs.lua` or run the job statements in `install/esx.sql`. Existing jobs keep their framework definitions. Confirm the grades and boss flag, then assign at least one Owner.

## 3. Set up storage

With `Job.Society.enabled`, the script creates `gs_verdant_society` and `gs_verdant_society_transactions` on startup. If the runtime database account lacks permission to create tables, have your database administrator run `install/society.sql` first.

Equipment placement, grow and processing state, stock and sales history, supply orders and curtain state are stored in resource KVP. Back up that storage as well as MySQL before migrating the server.

## Source Edition

The unescrowed Source Edition was released at 1.0.1. The 1.0.2 update is the standard escrowed edition.

Install the 1.0.1 Source Edition under the same `gs_verdant` resource name. If moving to the 1.0.2 standard package, follow the update steps below and merge your settings into the supplied configuration. Back up the resource KVP and keep the same database so equipment, stock, orders and society balances carry over. The UI uses the included HTML, CSS and JavaScript directly. See `LICENSE.txt` for the personal-use terms.

## Update an existing server

1. Back up the script settings, resource KVP and database. Replace `gs_verdant` with the complete 1.0.2 package during a server restart. Keep the resource name so it uses the existing KVP.
2. Merge custom settings into the new configuration. Start with the 1.0.2 `config/smoking.lua` so you retain `Smoking.Rolling.paper`, `Smoking.Smoke.anims`, `Smoking.Smoke.fx` and the new puff timing. Reapply any custom values to those sections.
3. Update [Verdant Map](../verdant-map/installation.md#update-an-existing-server) in the same maintenance window. Start the map first, then the business script. Have players reconnect after the server starts.
4. Check saved equipment, shop stock, the society balance and outstanding orders. The default receiving bay keeps `Supplies.Crate.pos = vec3(12.17, 1.92, -4.5)`. It is through the green door at the east end of the basement corridor.

## 4. Verify the installation

- Join as a manager and verify access to the basement. Open the staff terminal, buy equipment and place it from inventory in a valid room.
- Order supplies, collect them from the receiving bay and run a batch through the machines.
- Stock the shop. Sign in as a customer, buy from a tablet and verify the item, stock and society balance.
- Verify the rolling prop, **E** puff animation and visible smoke with two clients. Move or repack a machine and check that it becomes solid after the player steps clear.
