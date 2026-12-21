# Troubleshooting

| Symptom | What to check |
|---|---|
| Tablet will not open | Load a character, check `Config.Open` and confirm the resource started. If the item is required, verify it is registered and in your inventory. |
| F8 reports the interface did not boot | Check `web/dist/index.html` and `web/dist/assets/`. Keep them together. Use FiveM's `nui_devTools` to inspect missing assets or browser errors. |
| No eligible vehicles | Check the active framework's vehicle schema, character ownership, impound, finance status and garage settings. Use `/autotabletadmin bridge` to see which adapters are active. |
| Photos will not upload | Start a compatible screenshot resource, keep the vehicle near the camera and verify the configured provider credential. Select `none` to use generated artwork. |
| Handover will not finish | Check buyer funds, current vehicle ownership, proximity and that both parties confirmed. Review the server log for the handover outcome. |
| Buyer cannot retrieve the vehicle | Check the selected garage and vehicle class. Configure a public handover garage ID and verify it with a sale on your garage setup. |
| Seller payout warning | Check the console or log webhook for the deal ID and amount, and verify the seller's balance before manually crediting any outstanding payout. |
| Staff panel unavailable | Check the account's ACE permission or framework group. See [Administration](administration.md). |
