# Troubleshooting

| Symptom | What to check |
|---|---|
| Props or screens appear in the wrong place | Start the LUMA map first and check the default origin and floor offsets in `config/locations.lua`. Keep `stream/` and the built `web/` files inside the job resource. |
| No target interaction | Start your selected target before the job, or set `Config.Target = 'none'` to use the E/G prompts. |
| A station says it is for staff | Assign the job configured for this location, `luma` by default. Check that the framework detected the correct character job. |
| The boss laptop is unavailable | Confirm you are at the level 1 office laptop and your framework recognizes your grade as a boss grade. The manual ESX install uses grade 5. |
| Items are missing or have blank icons | Merge every supplied item definition for your inventory, copy the images and restart in the documented order. |
| A VIP card cannot be issued | Check that VIP is enabled, the target player is nearby and the active inventory supports per-item metadata. Plain ESX inventory cannot issue these cards. |
| The event floor still appears in the lift | Button restrictions require the optional floor-access export. With the released map, the job enforces the event-area rule after visitors arrive. |
| Orders are handed over directly | Inventory hooks are required for the order-stash flow. Other inventory setups use the direct handover path. |
| The society balance is missing | Check the oxmysql connection, table permissions and `Job.Society.enabled`. Import `install/society.sql` if the tables need to be created manually. |

For support, see [Support & Discord](../../support.md).
