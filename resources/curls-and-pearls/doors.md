# Doors & Curtains

The main and side doors are hinged pairs that swing when pushed. The office, hall, restroom, stockroom, rear exit and restroom stalls also use the native door system. The map's door script initializes its entries as unlocked when their physics loads.

## Use a door-lock resource

Use the model and hinge for each door you want to manage. Enter both models and hinges for a double door if your lock resource supports a paired entry. Remove the matching entries from `client/doors.lua` before registering them with your lock resource so both scripts do not write to the same door. Leave the other entries in place for normal walk-in access.

| Door | Map ID | Model | Hinge coordinates |
|---|---|---|---|
| Main entrance, left | `gsfs_door_front_l` | `gsfs_gdoor_glass_l` | `vector3(120.40582, -157.75032, 55.01551)` |
| Main entrance, right | `gsfs_door_front_r` | `gsfs_gdoor_glass_r` | `vector3(121.25317, -159.56746, 55.01551)` |
| Side entrance, left | `gsfs_door_side_l` | `gsfs_gdoor_glass_l` | `vector3(122.45369, -148.97011, 55.01551)` |
| Side entrance, right | `gsfs_door_side_r` | `gsfs_gdoor_glass_r` | `vector3(123.13944, -147.08603, 55.01551)` |
| Office | `gsfs_door_boss` | `gsfs_gdoor_suite` | `vector3(138.14983, -145.90144, 55.01314)` |
| Hall | `gsfs_door_hall` | `gsfs_gdoor_suite` | `vector3(137.63184, -148.63887, 55.01314)` |
| Restroom | `gsfs_door_wc` | `gsfs_gdoor_suite` | `vector3(139.53311, -148.53328, 55.01314)` |
| Stockroom | `gsfs_door_stock` | `gsfs_gdoor_suite` | `vector3(141.72205, -142.51924, 55.01314)` |
| Rear exit | `gsfs_door_back` | `gsfs_gdoor_back` | `vector3(143.06122, -137.52562, 55.01384)` |
| Restroom stall 1 | `gsfs_door_wc1` | `gsfs_gdoor_stall` | `vector3(140.57275, -146.94241, 55.01384)` |
| Restroom stall 2 | `gsfs_door_wc2` | `gsfs_gdoor_stall` | `vector3(142.23288, -147.54665, 55.01384)` |
| Restroom stall 3 | `gsfs_door_wc3` | `gsfs_gdoor_stall` | `vector3(143.89299, -148.15088, 55.01384)` |

## Fitting curtains

The six fitting booths use paired curtains that open when a nearby player stands close to a doorway. They close as the player moves into the booth or away from the opening. The curtains are client-side props and have no collision. They provide visual privacy, while the hinged doors are the entries to use with a door-lock resource.
