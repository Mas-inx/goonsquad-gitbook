# Installation

1. Extract the package into your server’s resources folder. Keep all three resource folders together and retain their exact names. The bundle includes a `[palmroyale]` category folder.
2. Enable OneSync and install `ox_lib`. Install `ox_target` if you want the lift menu, DJ panel, individual TV controls and window curtains. Start these dependencies before the map.
3. Add the entries below to `server.cfg`.

```cfg
ensure ox_lib
# ensure ox_target
ensure palmroyale_exterior
ensure palmroyale_interior
ensure palmroyale_blossom
```

Uncomment the `ox_target` line if you installed it. When you need a specific start order, use the individual entries above. With **GS Coastline Customs** installed, ensure `gs_coastlinecustoms` before `palmroyale_exterior`. The exterior includes the shared ground-decoration override for both lots.

4. Restart the server and reconnect. Use your server’s usual admin tools to visit `vector3(-1610.4, -852.9, 9.95)`.
5. Walk through the front entrance, use the lift from each stop, swim and dive in the pool, and watch one full Blossom cycle. Check the [media permissions](usage.md) with an administrator and a regular guest.

The package contains the built screens. Setup needs no database import or UI build. See [Resource manifest dependencies](https://docs.fivem.net/docs/scripting-reference/resource-manifest/#dependency) for the OneSync constraint.
