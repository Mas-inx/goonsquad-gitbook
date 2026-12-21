# Troubleshooting

| Symptom | Check |
|---|---|
| Together or the band does not open | Check ox_lib, oxmysql and character load errors. Check the keys in **Settings → Key Bindings → FiveM**. |
| The wristband is unavailable | If `Config.Band.needItem` is enabled, register `gsl_band` and give the character the item. Close other focused menus before opening the band. |
| A florist purchase fails or an item does not work | Check the selected inventory, item IDs, account funds and carry capacity. Restart the inventory and the resource after merging the definitions. |
| Partner calls are unavailable | Check that pma-voice is started and `Config.Talk.enabled` is true. Finish any active call before starting a partner call. |
| A custom wallpaper is missing | Match the configured filename and extension exactly to `web/wallpapers/`, then restart the resource. |
| A scene has missing animation or props | Keep the entire `stream/` directory and the props archetype file. Confirm both players are in range on the same routing bucket. |
| The courthouse clerk is absent | Check `Config.Courthouse.enabled` and whether `gs-marriage` is active. |
| Old settings or memories are missing | Verify the same framework character ID is in use and all `gsl_` tables were restored from the correct database. |

For support, include the framework, inventory and target names, relevant client and server logs and the action you attempted. [Goonsquad Studios support](../../support.md)
