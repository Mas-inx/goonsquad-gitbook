# Configuration & Integration

## Locations

| Location | World position |
|---|---|
| Main entrance | `vector3(-1610.4, -852.9, 9.95)` |
| Vehicle gates | `vector3(-1563.7, -847.6, 9.5)` and `vector3(-1612.3, -805.9, 9.5)` |
| Ground lift | `vector3(-1603.902, -870.789, 9.950)` |
| Rooftop lift | `vector3(-1603.902, -870.789, 19.350)` |
| DJ booth | `vector3(-1619.174, -863.100, 10.970)` |
| Diamond Blossom | `vector3(-1614.2928, -857.4050, 38.5500)` |

## Doors and gates

Interior swing doors use native door behavior. The front and rear sliding entrances and exterior vehicle gates have their own movement logic. Configure job and grade access in your server’s door-lock resource where it supports the selected door. Capture the actual door model and world coordinates in game. Avoid registering a second movement controller for a scripted sliding entrance or gate.

## Diamond Blossom

Edit `palmroyale_blossom/config.lua` for opening and closing times, pauses, rotation, colors and effect distances. The shipped cycle takes 48 seconds. The outer and inner petals open in sequence, hold, close and hold again. The disk turns every 80 seconds and the diamond turns in the opposite direction every 240 seconds.

Leave the geometry settings unchanged unless you are also replacing the corresponding models. The sculpture uses the shared game clock so players see the same phase of the cycle.

## Map overlaps

Palm Royale Exterior replaces part of the stock Del Perro lot, collision, occluders and `nodes460.ynd`. If another map replaces the same files, review the overlap before starting both. For Coastline Customs, follow the [installation order](installation.md). The shared `ma@sm_23_0.ybn` override affects ground decorations.
