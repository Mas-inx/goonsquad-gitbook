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

The unescrowed Source Edition was released at 1.0.1. The 1.0.2 update is the standard escrowed edition.

Install the 1.0.1 Source Edition under the same `gs-verdant-map` resource name. If moving to the 1.0.2 standard package, use the update steps below. If you run the business script, start it after the map. See `LICENSE.txt` for the personal-use terms.

## Update an existing server

1. Back up your local settings and take the server offline for the update.
2. Replace the complete map folder with the 1.0.2 package. Reapply your settings to the new configuration files. Keep the folder named `gs-verdant-map`.
3. Check other Morningwood maps for overlapping `sm_lod_slod2_11_10_12_07_09_children.ydd` and `sm_lod_slod3_children.ydd` replacements. Resolve any overlaps before starting the server.
4. Start the server with the map before the business script, if installed. Have players reconnect to receive the updated collision and distance models.

## Verify the venue

- Visit Morningwood at `vector3(-1450.754, -397.263, 34.90)`. Walk the retail floor, mezzanine, exterior court and basement stair access.
- Check the green wall and lounge court, basement wall above the grow-room door frames, and both sides of the security airlock. View the building from farther away to check the distance transition.
- Call the lift from both landings. Ride up in first person, check both screens and confirm the doors reopen when a player stands in the doorway during closing.
- With the business script installed, verify that only the interactive tablets and terminal remain. Stop and start the script on a test server to check the storefront handoff.
