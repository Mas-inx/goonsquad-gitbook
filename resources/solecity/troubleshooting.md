# Troubleshooting

## Old walls or invisible collision block the store

Check the server console for a neighboring-map warning. If using SWIRLZ, keep its standard **10store-swirlz** name and ensure it before Sole City. Its folder name must sort before **gs-solecity** so the Sole City collision takes precedence for the shared block. Remove legacy compatibility helpers for the standard installation.

If a different map edits the same lot, compare the streamed collision and occlusion filenames and reconcile the overlap before running both. Reconnect after changing the map setup and check the street, entrance and rear alley.

## Posters or the blade sign stay static

Approach within **95 m** of the shop center. Verify `web/dui/` is present with both HTML files and the full `img/` folder. Keep `sc_solecity_media.ytd`, `sc_solecity_txd.ytd` and `gtxd.meta` together. Test after reconnecting if the screen textures fail to load after a restart.

## Entrance or office door has the wrong lock state

Check for duplicate registrations in your door-lock resource. If it manages the door, remove the matching entry from `client/doors.lua`. See [Doors](doors.md) for model names, coordinates and default behavior.

## Asset entitlement error

For the escrowed edition, confirm that the server license key has access to the asset and that the whole `gs-solecity` folder is installed. A Source Edition installation uses its bundled unencrypted files.
