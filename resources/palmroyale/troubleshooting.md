# Troubleshooting

| Symptom | What to check |
|---|---|
| The shell loads but rooms are missing | Check that all three resources started and that the interior’s `nc_interior_manifest.ymf` and collision ship with its archetype files. Restart the server and reconnect. |
| Nearby ground or scenery overlaps | Check for other Del Perro lot or traffic changes. Start Coastline Customs first when it is installed. |
| No lift menu, curtains, or TV targets | Start `ox_target` and `ox_lib` before Palm Royale. Use the displayed landing keys for the lift when targeting is unavailable. |
| DJ controls report no permission | Grant `palmroyale.dj` to the correct principal and confirm that the player inherits it. |
| A screen fails to play a link | Check that the URL is HTTPS and playback is allowed by the host. Try a direct supported media URL. For YouTube, confirm the resource’s public `/palmroyale_interior/yt` page is reachable on the server’s HTTPS host. |
| The Blossom does not move | Confirm `palmroyale_blossom` started after the exterior. Reconnect near the venue and give the models time to stream. |
| Pool visuals are wrong after updating | Remove the older copy of the map, restart the server and reconnect so only the current pool collision and lighting load. |

For support, include the resource version, game build, exact location, client and server errors, and the names of nearby map resources. See [Support & Discord](../../support.md).
