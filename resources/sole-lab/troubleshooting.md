# Troubleshooting

## The supplier is missing or behind a wall

The default position is inside the optional Sole City map. Place `Config.Shops.supplier.coords` where the NPC is reachable on your map. Restart and reconnect after changing it.

## Equipment cannot be purchased, used or placed

Check the registered item names, your carrying capacity and the selected inventory adapter. If using standalone with ox_inventory, confirm the equipment server exports are wired. Place the workbench before placing a machine. Check local road, water, slope and spacing rules. See [Installation](installation.md).

## The lab or a screen is invisible

Keep all `stream/` and `web/` files together. Restart the server and reconnect after replacing streamed files. Check the server console for manifest or asset entitlement errors. Move within range of the lab to activate machine displays.

## Cleaning orders do not arrive

Verify `Config.Service.enabled` and toggle `/solewash` near a lab you own that has both a washer and dryer. Stay near the bench while awaiting a customer and finish existing orders to free a slot. Check the career hub's Orders tab for the current stage and remaining time.

## Progress appears missing

Check whether Sole Lab selected SQL or JSON on startup. Keep the original backend and resource folder during an update. Restore your backup of `storage/data.json` or the original SQL tables if needed.
