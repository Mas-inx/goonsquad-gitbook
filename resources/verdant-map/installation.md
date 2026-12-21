# Installation

1. Extract `gs-verdant-map` into your server's resources directory. Keep the exact folder name and the complete `stream/` directory.
2. Use FiveM Legacy game build 3258 or newer with OneSync enabled. The following is the minimum documented build. Keep a newer build if your server already runs one.
3. Start your framework and target provider first if you use them. Add the map after those entries in `server.cfg`.

```cfg
set sv_enforceGameBuild 3258
set onesync on
ensure gs-verdant-map
```

If you also own the [GS Verdant business script](../verdant/installation.md), install its framework, database and inventory requirements and place `ensure gs_verdant` **after** `ensure gs-verdant-map`. The map needs no job, items or database for its own features.

For the escrowed edition, use the entitled download from the Cfx portal. Keep the three archetype files, `gtxd.meta` and `verdant_timecycle_mods.xml` together with the streamed files.

## Source Edition

Install this edition under the same `gs-verdant-map` resource name. When replacing an existing copy, use the update steps below and have players reconnect after restarting the map. If you run the business script, start it after the map. See `LICENSE.txt` for the personal-use terms.

## Update an existing server

1. Back up your local settings and stop `gs-verdant-map`. If you also run the business script, stop `gs_verdant` first.
2. Replace the complete map folder with the 1.0.1 package. Its updated `stream/verdant_mlo.ybn` fixes the feature stair half-landing. Its updated `stream/col_verdant_ext.ybn` restores collision at the lounge terrace beside the planter seating.
3. Reapply your settings to the new Lua configs and start the map. Start `gs_verdant` after it if installed.
4. Have all players reconnect so they load the updated collision. Walk through the feature stair half-landing and the lounge terrace to verify both fixes.

## Verify the venue

- Visit Morningwood at `vector3(-1450.754, -397.263, 34.90)`. Walk the retail floor, mezzanine, exterior court and basement stair access.
- Call the lift from both landings. Take two players on a ride, check both screens and confirm the doors reopen if someone stands in the doorway while they close.
- With the business script installed, verify that only the interactive tablets and terminal remain. Stop and start the script on a test server to check the storefront handoff.
