# Troubleshooting

| Symptom | What to check |
|---|---|
| Old and new buildings overlap, or roads have gaps | Confirm only one copy of `gs_mrpd` is running. Check resources that replace Mission Row buildings, occlusion or collision. Keep all streamed files, including those with stock file names. |
| Drivers follow the old road | The diversion uses `stream/nodes464.ynd`. Remove or reconcile other replacements of that same node file before retesting the route. |
| A room, stair or doorway disappears | Reconnect and check that `interior_rooms.lua` loads before `client.lua`. Report the building, doorway, direction of travel and camera view if the problem persists. |
| A door opens without checking the job | Register that door in your locking resource and assign access there. See [Doors](doors.md). |
| An elevator does not move | The lifts are decorative. Use the stairs between levels. |
| Ambient pedestrians avoid the courtyard or yards | Pedestrian paths and ambient scenarios are intentionally blocked within the campus zones. |
| A character spawns below the map | Update saved spawns or your police spawn settings to a valid position in [Configuration & Integration](configuration.md). |

For support, include **1.0.0**, your server artifact and game build, the coordinates, relevant client errors and nearby map resources. See [Support & Discord](../../support.md).
