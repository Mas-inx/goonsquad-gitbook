# Configuration & Integration

The resource works as a standalone map. Position existing duty, stash, evidence, garage and impound interactions using your police and garage settings. The map places a police blip automatically. If your existing police script already adds one, use its settings to remove the duplicate.

## Campus coordinates

The positions below are waypoints. Use the interaction table for suggested standing positions and vehicle headings.

| Location | World position |
|---|---|
| Courtyard, Sinner Street side | `vector3(418.0, -954.0, 28.6)` |
| HQ courtyard entrance | `vector3(459.0, -947.5, 28.6)` |
| HQ basement garage entrance | `vector3(482.9, -888.0, 24.4)` |
| Skybridge | `vector3(476.0, -954.0, 33.0)` |
| SWAT courtyard entrance | `vector3(464.5, -963.5, 28.6)` |
| SWAT vehicle hall | `vector3(473.0, -988.0, 27.0)` |
| Training Academy entrance | `vector3(439.0, -963.5, 28.6)` |
| Impound lot | `vector3(467.0, -852.0, 25.6)` |
| Rooftop helipad | `vector3(477.0, -900.5, 38.9)` |

## Suggested interaction positions

| Integration | Position |
|---|---|
| Duty toggle at HQ reception | `vector3(461.8, -939.4, 29.6)` |
| Personal lockers | `vector3(481.2, -897.0, 29.6)` |
| HQ armory counter | `vector3(460.2, -927.0, 25.4)` |
| SWAT armory counter | `vector3(476.8, -974.8, 29.6)` |
| Evidence intake | `vector3(463.8, -934.8, 25.4)` |
| Booking desk | `vector3(475.8, -942.6, 25.4)` |
| Patrol spawn in HQ garage | `vector4(482.9, -890.5, 24.9, 0.0)` |
| Patrol spawn in SWAT bay 2 | `vector4(469.9, -988.0, 27.5, 180.0)` |
| Impound spawn | `vector4(467.0, -852.0, 26.0, 270.0)` |
| Helipad spawn | `vector4(477.0, -900.5, 39.4, 180.0)` |

## Door control

Use `access_layout.lua` for per-door integration or `setr gsmr_automatic_vehicle_doors 0` to hand off all automatic shutters and gates. Relative approach widths and distances apply to the map’s automatic doors. The door list includes models and positions. [Doors](doors.md)

## Client behavior

Near the campus, the client pins the three custom interiors and recovers missing player or gameplay-camera rooms at verified thresholds. It also keeps ambient pedestrian paths and scenarios out of the campus footprints, courtyard and secure yards. Traffic uses the streamed `nodes464.ynd` replacement.

On servers emitting `QBCore:Client:OnPlayerLoaded`, the map can recover a character whose saved spawn ends up below the playable campus. The fallback places the character in the courtyard at `vector3(440.0, -954.0, 29.65)`. The map does not require the event to load.
