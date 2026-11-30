# Doors

The campus uses native door models. Use your existing door-lock resource for job, grade or key access. Select doors at their physical location so the lock entry uses the entity’s position.

| Area | Model or behavior |
|---|---|
| General HQ interior doors | `v_ilev_ph_gendoor004` |
| Server, interrogation and observation rooms | `v_ilev_ph_gendoor002` |
| Offices, conference room, SWAT briefing and classroom | `v_ilev_fib_door1` |
| Armories, evidence and secure rooms | `v_ilev_arm_secdoor` |
| Individual HQ holding cells | `v_ilev_ph_cellgate` |
| HQ and SWAT vehicle bays | `v_ilev_bl_shutter2`, vertical shutter |
| Academy service dock | `prop_abat_slide`, sliding gate |
| Raised Academy loading dock | Two `prop_fnclink_07gate1` leaves |
| Main entrances and skybridge | Open passages |

The six holding-cell gate hinges are at **x 479.2**, **z 25.556**, with **y** positions **-925.35**, **-922.45**, **-919.55**, **-916.65**, **-913.75** and **-910.85**.

The raised Academy dock leaves are at **x 449.4** and **453.4**, **y -1010.88**, **z 29.427**. Check both leaves if configuring a paired lock. Test pedestrian doors and vehicle shutters after reconnecting.
