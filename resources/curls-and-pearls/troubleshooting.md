# Troubleshooting

## Old walls, parked cars or invisible collision on the lot

Make sure all three streamed folders are installed with the map. The resource replaces parts of the original Hawick block, hides individual fixtures and disables parking spawns in the new lot. A map that ships replacement geometry, collision or occlusion files for the same block may overlap. Compare filenames from `stream/vanilla_cut/` with the other map and test Curls & Pearls by itself to isolate the conflict.

## A managed door keeps unlocking

Remove the matching entry from `client/doors.lua` and let your door-lock resource manage it. For a paired entrance, check both model names and hinge coordinates. See [Doors & Curtains](doors.md).

## A showroom mirror is hidden when viewed from the fitting lounge

The showroom mirror mesh is hidden while viewed from the fitting lounge so the lounge mirror can render. Check the showroom mirrors again from inside the showroom.

## Missing models, lights or display effects

Keep the release's `stream/gsfs/` and `stream/gsfs_props/` directories and `gsfs_timecycle.xml`. Reconnect after restarting the resource, approach the building and walk into the showroom before checking the animated display and lighting.

## Asset entitlement error

For an escrowed download, check that the server key has access to the Curls & Pearls asset and that you installed the complete delivered package.
