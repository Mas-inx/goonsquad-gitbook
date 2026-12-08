# Installation

1. Extract the archive into your server’s resources directory. The folder must be named `gs_mrpd` and contain `fxmanifest.lua` directly.
2. Keep all Lua files, `interior_lighting.xml` and the complete `stream/` directory together.
3. Disable any other map replacing the Mission Row block. Check [Troubleshooting](troubleshooting.md) if you run nearby road, collision or traffic edits.
4. Add the resource to `server.cfg`.

```cfg
ensure gs_mrpd
```

5. Restart the server, reconnect, and navigate to the **Mission Row Police Department** blip or use your existing admin tools to visit **vector3(459.0, -948.0, 29.6)**.

There are no framework, database or build dependencies for the map. The map runs on FiveM Legacy game build 3258.

## Update from 1.0.0

1. Stop `gs_mrpd` and back up the installed folder and your existing locks.
2. Replace the full `gs_mrpd` folder with 1.1.0. The update ships new door geometry, collision, placements and controller Lua together.
3. Review any existing door entries at the entrances, garage bays, secure yard and impound lot against the new locations. [Doors](doors.md)
4. Restart the server and reconnect.

## Check the installation

- Walk from the courtyard into HQ. Check the lobby stairs, upper-floor skybridge and SWAT vehicle hall.
- Walk through the Training Academy lobby, range and loading dock.
- Push through both leaves at each new entrance. Drive through the HQ garage, each SWAT bay and both secure yard gates. Verify the Academy service shutter and impound gate open as you approach and close after you clear them.
- If using a door-lock resource, test both authorized and unauthorized characters after reconnecting.
- Inspect the arrival court sidewalk and impound lot around the viaduct for continuous pavement and collision.
- Drive the Atlee Street diversion in both directions and check ambient traffic at both junctions.
- Reconnect near the campus and verify that the player and camera see the same interior when crossing doors and stairs.
