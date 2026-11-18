# Doors

Sole City uses the game's door system. The two entrance leaves are automatic sliding doors with a configured activation distance of **4.5 m**. The office door swings on its hinge. All three are unlocked by default.

| Door | Door ID | Model | Position |
|---|---|---|---|
| Entrance left | `gs_solecity_front_l` | `v_ilev_bl_doorsl_l` | `vec3(-20.67044, -107.16247, 56.10000)` |
| Entrance right | `gs_solecity_front_r` | `v_ilev_bl_doorsl_r` | `vec3(-18.22726, -108.05172, 56.10000)` |
| Office | `gs_solecity_office` | `sc_door_office` | `vec3(-11.49091, -85.83060, 57.36610)` |

For access control, configure the entrance as a pair of sliding doors and the office as a single hinged door in your existing door-lock resource. Use the positions and models above. Disable the relevant entries in the editable `Doors` table in `client/doors.lua` if your door-lock resource takes over registration and state. Test the sliding action and configured lock state after a full reconnect.
