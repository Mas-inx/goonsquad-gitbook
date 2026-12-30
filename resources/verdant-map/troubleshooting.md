# Troubleshooting

| Symptom | Check |
|---|---|
| The old storefront or props overlap Verdant | Check for another resource replacing the Morningwood block. Verdant hides the base-game props on the site, while another map may load its own placements. |
| The old storefront appears at a distance | Check for overlapping replacements of `sm_lod_slod2_11_10_12_07_09_children.ydd` or `sm_lod_slod3_children.ydd`. Keep the full 1.0.2 map resource. |
| Invisible collision blocks the airlock, landing or terrace | Check that `verdant_mlo.ybn` and `col_verdant_ext.ybn` are from the 1.0.2 package, then restart the server and reconnect. Check any overlapping maps if the obstruction persists. |
| The building loads without some textures or lighting | Keep the complete `stream/` directory, the texture parent file and timecycle data. Confirm you are on a supported Legacy build. |
| The lift has no prompt | Confirm `LiftConfig.Target` matches the provider you started, or use `'none'` for built-in E/G prompts. |
| The lift will not take a player to a floor | Check their job and grade against the floor rule in `lift/config.lua`. The basement is reached using the stairs. |
| The lift props or screen textures are missing | Verify OneSync is enabled and the lift archetype, models and texture dictionary are installed. Reconnect and approach the landing again. |
| The map still shows its display storefront | Confirm the companion folder is `gs_verdant`, the map starts first and the business script finishes startup. |
| The account lacks the required entitlement | For the escrowed edition, start the Cfx download on a server with the asset entitlement. [Cfx Asset Escrow](https://docs.fivem.net/docs/server-manual/asset-escrow/) |

For support, include the game build, active target provider, any other map using the block and the client or server log for the issue. [Goonsquad Studios support](../../support.md)
