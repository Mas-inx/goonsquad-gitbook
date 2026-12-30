# Troubleshooting

| Symptom | What to check |
|---|---|
| Script will not start or scenes lack props | Start the required `gs-armcandy-models` resource first and keep both folder names exact. Confirm OneSync is enabled. |
| Items are missing or do nothing | Use the setup template for your active inventory, then restart the inventory and script. Keep item IDs consistent with the configuration. |
| The boutique supply shop is missing | Start `gs_curls-and-pearls` and leave the location on `enabled = 'auto'`. Check the default supply shop separately. |
| The menu closes or a scene leaves the camera active | Use `/accancel`. Check key conflicts and character eligibility in `config.lua`. |
| Progress disappeared after switching storage | Restore the old storage backend and its backup. Keep the same resource name and character identifiers. |
| A bag will not sell | Empty its stash, check the buyer is nearby, and use the bag card for a serial-specific handoff. |
| The runway option is unavailable | Check `Config.Runway.enabled`, the character rank, cooldown, and that the selected bags meet the show requirements. |

Include the console error and your framework, inventory and target adapter when contacting [support](../../support.md).
