# Troubleshooting

Set `Config.Debug = true` while investigating, reproduce the problem once, and capture the complete `[gs-vehicledesigner]` and `[gsvd]` lines from both the server console and the player's F8 console.

---

## Startup and Database

### `oxmysql exports are not available`

Start `oxmysql` before the designer:

```cfg
ensure oxmysql
ensure gs-vehicledesigner
```

Confirm the database credentials are valid and that `oxmysql` reached the database before the designer initialized.

### Designs are not saving

The tables are created on boot, so a failed migration usually points at database permissions. Check the server console for MySQL errors during startup and confirm the account may create tables in that schema.

### The pool never finishes booting

The vehicle pool waits for the database migration to finish. If the event never fires, it polls for the base table and gives up after roughly 30 seconds with a clear error. That error almost always means `oxmysql` is not connected.

---

## Vehicles and the Pool

### No vehicles appear in the studio

1. Confirm files are under `gs-vehicledesigner/vehicle_templates/`.
2. A model is only discovered when a `vehicles.meta` in the tree declares it **and** the matching `<model>.yft` plus `<txdName>.ytd` exist somewhere in the tree. A model with metas but no stream files, or stream files with no meta, is skipped.
3. Run `gsvd_rescan` and read its summary.
4. Run `gsvd_pool_status` to see what the resource actually provisioned.

### An escrowed vehicle is missing or cannot print

1. Confirm the original licensed pack is started and the vehicle spawns normally. If you set `NativeLiveries.resources`, include the pack's exact resource name.
2. Run `gsvd:nativecheck` in the server console and review the model entry and diagnostics in `gsvd-native-compatibility.json`. Resolve any duplicate model or shared texture ownership reported there.
3. Check the [reserved slot entry](vehicles.md#escrowed-vehicles) under `NativeLiveries.vehicles` and restart the Designer after editing it.
4. Stand next to the matching networked vehicle and run `gsvd:liverydiag` in F8 to see the available livery counts and whether the texture dictionary is loaded. Confirm the index and texture mapping with the creator, then click **Check compatibility** in the studio.

### New vehicles do not stream after the first boot

The first boot that converts a vehicle writes the generated files, then prints a restart banner. FiveM only mounts those files on the next start.

```text
[gs-vehicledesigner] New vehicle assets were materialised.
Restart the server for the vehicles to take effect.
```

Restart once more. Later restarts are instant because unchanged vehicles are skipped by content signature.

### A changed template was not reconverted

Each vehicle is signed at `data/<model>/signature.json`. If a template changed but was not picked up, delete that model's `signature.json` and restart, or run `gsvd_rebuild_pool`.

### A vehicle shows as locked or full

Every model has 16 live slots. A card shows **SLOTS FULL** when that model's slots are occupied, even if a clone has room. When the model and all its clones are full, the next rebuild mints a new series clone automatically.

- Delete unused published designs to free slots immediately, with no restart.
- Run `gsvd_expand <model>` to force the next clone now, then restart so it streams.
- Remember a clone is a separate spawn code: designs on `viper_2` fit `viper_2`, not `viper`.

### Paint does not cover part of the body

The converter reports any paint-family shader it cannot convert, per vehicle, at boot. A body part using an unsupported shader keeps its original material and cannot receive a livery. Capture the conversion warnings for that model when reporting it.

### A car pack's tuning parts or wheels are missing

Extra streamables are attached to the nearest model folder that contains a model YFT. In a flat folder with several models, matching uses `<model>*` name prefixes; unclaimed files are copied to `stream/_shared/`. Check that folder and the discovery warnings for duplicate filenames. Per-model folders make ownership clearer. Standalone exports copy the main YFT, optional high-detail YFT, model YTD, and model metadata; tuning parts, shared assets, and shared layouts need to be packaged separately.

---

## Inventory

### Livery item definition was not found

The item in `Inventory.itemName` does not exist in the detected inventory backend.

1. Install the matching snippet from `gs-vehicledesigner/install/`.
2. Confirm the item name is identical in both files.
3. Restart the inventory or the server so its item list reloads.
4. Confirm the intended inventory resource starts before the designer.

### Using the item does nothing

1. On `ox_inventory`, confirm the item definition still carries `client.export = 'gs-vehicledesigner.useLiveryItem'`.
2. On AK47 Inventory, confirm the `server.onUse` callback from the install snippet is intact.
3. Every other backend uses a server-side usable handler that is registered about a second after startup; confirm the resource started cleanly.

### "This livery fits X, not the nearby vehicle"

Printed items are locked to the model they were printed for, including series clones. Check the item metadata against the vehicle you are standing next to.

### The item is consumed but nothing happens

The target vehicle must be networked. A locally spawned, non-networked vehicle is rejected before anything is consumed. If `requirePlayerOwnedVehicle` is enabled, the plate must also exist in the framework's owned-vehicle table.

---

## Media and Item Images

### Item images are blank or show only the fallback icon

1. A real vehicle render requires `AssetUploadProvider` set to `discord` or `fivemanage`. The `database` provider produces no public URL.
2. Confirm the matching credential is set in `server/credentials.lua`.
3. With `ox_inventory`, the image host must be allowed in ox's `inventory:validhosts` convar.

### `Media upload request failed` with FiveManage

1. `AssetUploadProvider` is exactly `'fivemanage'`.
2. `GSVD.Credentials.FiveManageApiKey` contains an active token with file-upload access.
3. The default `base64Endpoint` has not been replaced with a dashboard or CDN URL.
4. The server can make outbound HTTPS requests to FiveManage.
5. The account has storage and request capacity available.
6. `retentionExempt` is permitted for that token; it ships as `true`.

The endpoint is already supplied:

```text
https://api.fivemanage.com/api/v3/file/base64
```

With debug enabled the log includes the returned HTTP status. Include it in a ticket, with the API key removed.

### Discord upload fails

- Confirm the full webhook URL is in `server/credentials.lua`.
- Only genuine Discord webhook hosts are accepted; a proxy or shortener URL is rejected.
- Confirm the webhook still exists and can post in its channel.
- Confirm `AssetUploadProvider = 'discord'`.

Rotate a webhook if it ever appears in logs, screenshots, or a repository.

### Uploads time out or return the busy message

Vehicle renders are large, and base64 inflates them further. The `upload` queue bounds how many run at once.

- A full pending queue returns `busyMessage` immediately.
- Raising `maxConcurrent` reduces waiting on a strong host but increases CPU, bandwidth, and provider pressure.

### AI generation fails with a provider message

AI images need a hosted provider. With `AssetUploadProvider = 'database'` the resource refuses to host generated media and says so directly. Model execution, timeouts, and keys belong to the companion resource, not to the designer.

---

## The Studio

### The studio does not open

1. Check F8 and the server console for errors.
2. If `Designer.requireStation = true`, confirm the player is inside a station's `interactDistance`.
3. If `Access.allowEveryone = false`, confirm the player has the ACE, a listed job and grade, admin access, or an active pass.
4. Check the player’s assigned ACE, job grade and any active designer pass against your access settings.

### The studio opens with no vehicle selected

This is expected: opening the studio resets the selection. Choose a vehicle from the catalog. `RequireDriverSeat` filters the nearby-vehicle context but does not select a card or prevent catalog-based editing.

### Painting does nothing on part of the model

Only converted paint surfaces accept paint. Glass, interior meshes, and unconverted materials deliberately block brush input. Switch to **UV Layout** to confirm where the design is landing.

---

## Liveries in the World

### The finish does not appear after fitting

1. Other players only see finishes within `Runtime.renderDistance`.
2. Check F8 for runtime texture binding lines; binding retries run for `retryWindowMs`.
3. Confirm the design is still published. Archived designs cannot be fitted again or restored through the owned-vehicle bridge. Already-loaded runtime textures are not immediately removed by deletion.

### The livery disappears after a restart

Only owned vehicles persist. A vehicle whose plate is not in the framework's owned-vehicle table receives a non-persistent finish that is gone once the entity is.

Confirm the row exists in `gs_vehicledesigner_vehicle_liveries` and that the vehicle respawns with the same plate.

Automatic respawn restoration is wired to `qbx_garages:server:vehicleSpawned`. Other garages and impounds need a hook in the open `server/vehicle_liveries.lua` bridge after the vehicle and plate are ready. The startup scan only restores entities that already exist when it runs.

### An edited design changed an already printed item

Printed metadata keeps the exact version, but all versions of a design share one live texture slot. Two nearby vehicles fitted with different versions can overwrite that slot's visible image. Publish separate designs when both looks need to appear together. Capture the design ID, item metadata, and version numbers when reporting a mismatch.

---

## Tebex

### Package grant says `package_not_found`

The command argument must match a package config key, `TebexPackageId`, `TebexPackageName`, or `Label`. Config keys are the least ambiguous.

### Offline player cannot claim

The identifier passed by Tebex must exactly match the framework identifier, or another identifier FiveM reports for that player when online. Test with an online source first, then inspect the stored `owner_identifier` in `gs_vehicledesigner_tebex_entitlements`.

### `package_used` with AI generations left

This is expected with the recommended rule:

```lua
RequireRemainingLiveriesToClaim = true
```

Once livery prints reach zero, leftover AI does not keep the pass claimable.

### Purchase granted twice

Pass a unique transaction value as the third command argument. Duplicates are only detected when the same package key and the same non-empty transaction ID are supplied.

---

## Information to Send Support

- GS Vehicle Designer version
- Server artifact version and framework (QBCore / Qbox / ESX / standalone)
- Inventory resource name
- Media provider (`database`, `fivemanage`, or `discord`)
- The full server console output from resource start, including the pool boot lines
- Any F8 client console errors
- The affected vehicle model and, for conversion problems, its template layout
- Exact action that reproduced the issue

Remove API keys, webhooks, database credentials, and player-private identifiers before sharing logs publicly.
