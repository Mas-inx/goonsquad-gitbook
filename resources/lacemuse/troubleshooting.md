# Troubleshooting

| Symptom | What to check |
|---|---|
| Script will not start or scenes lack props | Start the required `gs-lacemuse-models` resource first and keep both folder names exact. Confirm OneSync is enabled. |
| Items are missing or do nothing | Use the setup template for your active inventory, then restart the inventory and script. Keep item IDs consistent with the configuration. |
| The boutique supply shop is missing | Start `gs_curls-and-pearls` and leave the location on `enabled = 'auto'`. Check the default supply shop separately. |
| The menu closes or a scene leaves the camera active | Use `/musecancel`. Check key conflicts and character eligibility in `config.lua`. |
| Progress disappeared after switching storage | Restore the old storage backend and its backup. Keep the same resource name and character identifiers. |
| A wig leaves the player bald | Use `Config.Wear.mode = 'prop'` and check the model pack. Hair mode needs a streamed clothing collection and a server with clothing-streaming support. |
| A booking will not start | Place a Reveal Vanity, stay nearby and check the booking in the client book. |

Include the console error and your framework, inventory and target adapter when contacting [support](../../support.md).
