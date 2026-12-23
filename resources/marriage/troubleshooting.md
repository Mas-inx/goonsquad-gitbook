# Troubleshooting

| Symptom | What to check |
|---|---|
| **F10** does nothing | Confirm ox_lib and oxmysql started first, check the console for database errors and finish loading the character. Check FiveM's key bindings for conflicts. |
| I cannot buy a ring | Check the jeweller location, available funds and the three item definitions. Verify which inventory adapter you configured. |
| A proposal is refused | Stand close to the other player and confirm both characters are free to start a scene. Check character age, relationship status and whether either player already has an engagement or marriage. |
| The desk or cake interaction is missing | Start your supported target resource before GS Marriage or set `Config.Target = 'none'` for the **E** prompt. |
| Venue props or animations are missing | Recheck the resource folder name and the `stream/` contents. Compare the live server copy against the downloaded resource. |
| The skinned dress is missing | Check the `gsm_dress` order, clothing-streaming support and `Config.Outfits.clothing`. Set that option to `false` to use the included prop dress. |
| An existing marriage does not appear | Confirm GS Relationships supports the required exports, both scripts use the same database and the active character uses the original identifier. Reconnect as the affected character to trigger matching. |
| A changed surname appears in the marriage menu but not elsewhere | Check whether that integration caches character names. Use the surname event or the integration's refresh mechanism. |
