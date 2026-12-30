# Installation

1. Enable OneSync. Extract both release ZIPs into your FiveM resources directory. Keep the folder names `gs-armcandy` and `gs-armcandy-models`. Keep the model pack’s complete `stream/` directory, including the bags, props, animations and archetype file.
2. Start your framework, active inventory and target provider first. If using MySQL, start oxmysql with a configured database.
3. Register the items and install the inventory icons using [Inventory & Items](inventory.md).
4. Add the model resource before the script in `server.cfg`.

```cfg
set onesync on
ensure gs-armcandy-models
ensure gs-armcandy
```

Place `ensure gs_curls-and-pearls` before the script if you want the additional boutique supply shop. The default shop is available separately.

## Storage

`Config.Storage = 'auto'` uses oxmysql when it is available and JSON otherwise. With MySQL the script creates the players, bags, placed, owed, editions and stash tables with the prefix `gs_armcandy_`. Give the database account permission to create and update those tables. For local storage, keep `storage/` writable and back up `storage/data.json` after it is created.

## First run

Join with an eligible character and press **F3**. Open the supply shop, buy and place a station, complete a bag, wear it, and verify that the same serial and stash survive reconnecting. Test a player handoff and a runway on a test server.
