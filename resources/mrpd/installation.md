# Installation

1. Extract the archive into your server’s resources directory. The folder must be named `gs_mrpd` and contain `fxmanifest.lua` directly.
2. Keep both Lua files, `interior_lighting.xml` and the complete `stream/` directory together.
3. Disable any other map replacing the Mission Row block. Check [Troubleshooting](troubleshooting.md) if you run nearby road, collision or traffic edits.
4. Add the resource to `server.cfg`.

```cfg
ensure gs_mrpd
```

5. Restart the server, reconnect, and navigate to the **Mission Row Police Department** blip or use your existing admin tools to visit **vector3(459.0, -948.0, 29.6)**.

There are no framework, database or build dependencies for the map. The release was playtested on FiveM Legacy game build 3258.

## Check the installation

- Walk from the courtyard into HQ. Check the lobby stairs, upper-floor skybridge and SWAT vehicle hall.
- Walk through the Training Academy lobby, range and loading dock.
- Inspect the arrival court sidewalk and impound lot around the viaduct for continuous pavement and collision.
- Drive the Atlee Street diversion in both directions and check ambient traffic at both junctions.
- Reconnect near the campus and verify that the player and camera see the same interior when crossing doors and stairs.
