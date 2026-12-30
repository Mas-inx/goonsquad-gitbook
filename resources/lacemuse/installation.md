# Installation

1. Enable OneSync. Extract both release ZIPs into your FiveM resources directory. Keep the folder names `gs-lacemuse` and `gs-lacemuse-models`. Keep the model pack’s complete `stream/` and `meta/` directories. The clothing collections use the existing `stream/hair/` layout.
2. Start your framework, active inventory and target provider first. If using MySQL, start oxmysql with a configured database. Start any appearance provider you use before the script.
3. Register the items and install the inventory icons using [Inventory & Items](inventory.md).
4. Add the model resource before the script in `server.cfg`.

```cfg
set onesync on
ensure gs-lacemuse-models
ensure gs-lacemuse
```

Place `ensure gs_curls-and-pearls` before the script if you want the additional boutique supply shop. The default shop is available separately.

## Storage

`Config.Storage = 'auto'` uses oxmysql when it is available and JSON otherwise. With MySQL the script creates the players, wigs, regulars, jobs, placed and owed tables with the prefix `gs_lacemuse_`. Give the database account permission to create and update those tables. For local storage, keep `storage/` writable and back up `storage/data.json` after it is created.

## First run

Join with an eligible character and press **F4**. Open the supply shop, place all four stations, make and wear a wig, confirm natural hair restores when the wig is removed, and serve a client at the vanity. Test both wear modes if enabled.
