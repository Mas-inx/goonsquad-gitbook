# Doors

GS MRPD 1.1.0 adds paired swing doors at the HQ courtyard and arrival-court entrances, the SWAT lobby and the Training Academy lobby. The map also controls automatic shutters and sliding gates at the HQ garage, SWAT vehicle bays, Academy service dock, secure yard and impound lot.

## Default behavior

The eight entrance leaves use native swing-door physics. The nine vehicle shutters and gates open when a player approaches and close after the approach clears. The map handles movement and starts its managed doors unlocked. Use your server’s door-lock resource for police job, grade or key permissions.

Keep `access_layout.lua` installed for the default door behavior. It tells the map where to register each door and defines the approach zones for automatic shutters and gates. Deleting the file leaves the physical doors in the map and disables the built-in automatic opening and closing. If a door-lock resource takes over a door, configure any automatic movement in that resource.

## Hand doors over to a door-lock resource

`access_layout.lua` remains editable for this integration. For an individual door, remove its row from the table and register the same model and position in your locking resource. When locking an entrance pair, configure both leaves with their separate positions. Keep the streamed assets in place.

To let your locking resource manage all nine vehicle doors and gates, put this line in `server.cfg` before `ensure gs_mrpd`. The map continues to handle its swing doors. [Cfx replicated convars](https://docs.fivem.net/docs/scripting-reference/convars/#server-replicated-convars)

```cfg
setr gsmr_automatic_vehicle_doors 0
```

Restart and reconnect after changing the setting or layout. Test the locked and unlocked states with the same job and grade rules your players will use.

## Lock automatic doors with ox_doorlock

1. Remove the matching entries from `access_layout.lua`, or use the server setting above to hand off all nine automatic doors and gates.
2. Open `/doorlock` and select the actual shutter or gate. Use the model and world position listed below.
3. Enable **Automatic**. Enable **Locked** if the door should start locked, and set the groups and minimum grades allowed to unlock it.
4. Restart and reconnect after the handoff. Verify the door stays closed when locked and check how it opens and closes when unlocked.

MRPD's approach distances apply to doors its own controller manages. With Ox, the door follows Ox and the selected door model's automatic behavior. [Ox Doorlock settings](https://github.com/overextended/ox_doorlock#door-settings)

## Entrance swing doors

| Area | Map door ID | Model | World position |
|---|---|---|---|
| HQ courtyard entrance (left) | `gsmr_hq_court_l` | `gsmr_door_hq_court` | `vector3(457.55, -945.8, 29.9285)` |
| HQ courtyard entrance (right) | `gsmr_hq_court_r` | `gsmr_door_hq_court` | `vector3(460.45, -945.8, 29.9285)` |
| HQ arrival-court entrance (left) | `gsmr_hq_arrival_l` | `gsmr_door_hq_arrival` | `vector3(452.2, -937.45, 29.9285)` |
| HQ arrival-court entrance (right) | `gsmr_hq_arrival_r` | `gsmr_door_hq_arrival` | `vector3(452.2, -934.55, 29.9285)` |
| SWAT lobby (left) | `gsmr_swat_lobby_l` | `gsmr_door_swat_lobby` | `vector3(463.243, -962.2, 29.8785)` |
| SWAT lobby (right) | `gsmr_swat_lobby_r` | `gsmr_door_swat_lobby` | `vector3(465.757, -962.2, 29.8785)` |
| Training Academy lobby (left) | `gsmr_academy_lobby_l` | `gsmr_door_academy_lobby` | `vector3(437.643, -962.2, 29.9285)` |
| Training Academy lobby (right) | `gsmr_academy_lobby_r` | `gsmr_door_academy_lobby` | `vector3(440.357, -962.2, 29.9285)` |

## Automatic vehicle doors and gates

Use the door positions in this table when registering a lock. The approach centers in `access_layout.lua` are used for proximity checks.

| Area | Map door ID | Model | World position |
|---|---|---|---|
| HQ basement garage | `gsmr_hq_shutter_0` | `v_ilev_bl_shutter2` | `vector3(482.72, -886.08, 24.405904)` |
| SWAT vehicle bay 1 | `gsmr_swat_shutter_0` | `v_ilev_bl_shutter2` | `vector3(463, -995.68, 27.005904)` |
| SWAT vehicle bay 2 | `gsmr_swat_shutter_1` | `v_ilev_bl_shutter2` | `vector3(469.9, -995.68, 27.005904)` |
| SWAT vehicle bay 3 | `gsmr_swat_shutter_2` | `v_ilev_bl_shutter2` | `vector3(476.8, -995.68, 27.005904)` |
| SWAT vehicle bay 4 | `gsmr_swat_shutter_3` | `v_ilev_bl_shutter2` | `vector3(483.7, -995.68, 27.005904)` |
| Academy service dock | `gsmr_trn_shutter_11` | `prop_abat_slide` | `vector3(451.4, -1007.8, 30.722653)` |
| Secure yard west gate | `gsmr_yard_west` | `gsmr_gate_yard_west` | `vector3(410.21, -1019.92, 28.43)` |
| Secure yard east gate | `gsmr_yard_east` | `gsmr_gate_yard_east` | `vector3(488, -1015.42, 27.09)` |
| Impound gate | `gsmr_impound` | `gsmr_gate_impound` | `vector3(463.35, -868.06, 25.96)` |

## Other campus doors

| Area | Native model |
|---|---|
| General HQ interior doors | `v_ilev_ph_gendoor004` |
| Server, interrogation and observation rooms | `v_ilev_ph_gendoor002` |
| Offices, conference room, SWAT briefing and classroom | `v_ilev_fib_door1` |
| Armories, evidence and secure rooms | `v_ilev_arm_secdoor` |
| Individual HQ holding cells | `v_ilev_ph_cellgate` |
| Raised Academy loading dock | Two `prop_fnclink_07gate1` leaves |

The six holding-cell gate hinges are at **x 479.2**, **z 25.556**, with **y** positions **-925.35**, **-922.45**, **-919.55**, **-916.65**, **-913.75** and **-910.85**.

The raised Academy dock leaves are at **x 449.4** and **453.4**, **y -1010.88**, **z 29.427**. Configure both leaves if using a paired lock.
