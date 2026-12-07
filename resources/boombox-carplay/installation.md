# Installation

1. Unzip. You get one folder: `gs-boombox-carplay`. Put it in your server's `resources/`.
   Do not rename it (the ox_inventory item wiring in [Inventory](inventory.md) uses the name).
2. Add to `server.cfg`:
   ```
   ensure gs-boombox-carplay
   add_ace group.admin gsbc.admin allow
   ```
   If you use ESX / QBCore / QBox / ox_inventory / oxmysql, start them **before** this line.
   For the native ESX inventory, follow the item SQL and start order in [Inventory](inventory.md#native-esx-inventory).
3. Make sure OneSync is on (`set onesync on`). It works without, but then the server has to
   believe clients about where they are (the doctor tells you).
4. Start the server. The console prints one line:
   ```
   [gsbc] INFO  started v1.0.2 | framework=standalone | items=standalone | store=file (...) | onesync=on | stations=6 | demo tracks=3
   ```
   A typo in a config file is printed right below it as `[gsbc] WARN  config.lua: ...`.

The release comes prebuilt and uses file storage by default. Keep `data/` inside the resource writable so playlists and queues can be saved there.

Requirements: a current FiveM server artifact (the manifest uses `lua54`). No framework is required. With no inventory, set `Config.Boombox.item.required = false` and
`Config.Shop.enabled = false` so ordinary players can place speakers. The speaker shop supports `ox_inventory` and native ESX inventory. See [Inventory](inventory.md#native-esx-inventory) for the native shop requirements.

## Inventory and First Use

1. Define the items in [Inventory](inventory.md), or disable the item requirement for standalone command placement.
2. Set permissions, destinations and screen/vehicle preferences in [Configuration](configuration.md).
3. As an administrator, place a speaker with `/boombox`, confirm its placement preview, open its library and play **Neon Drive**.
4. Test `/gsbc doctor` in game and `gsbc doctor` in the server console.
5. Play a track from your audio host with two players. Check that playback stays in sync and that walls and closed vehicles muffle the sound.
6. Check the carry animation, fitted screen alignment, item returns and refunds. Try returning an item with a full inventory. If you use vehicle keys, routing buckets or multiple characters per player, check that access follows those settings.
7. Restart the resource and confirm that saved playlists and queues reload.

The optional `npwd_gs_boombox` app is a separate ZIP for servers using NPWD. See [Phones & QR Remotes](phones.md) for setup.

## Asset Escrow

The manifest leaves only these Lua files open:

| File | Purpose |
|---|---|
| `config/config.lua` | Commands, keys, permissions, audio, cars, shop, phones and feature settings |
| `config/stations.lua` | Radio definitions |
| `config/props.lua` | Speaker models, items and carry calibration |
| `config/server.lua` | Storage and position-check policy |
| `server/bridge.lua` | Framework identity, inventory and usable-item integration |
| `shared/phoneapps.lua` | In-game phone app adapters |
| `shared/messages.lua` | Lua notifications and refusal wording |

Keep the bundled NUI assets in the resource so the interface can load.
