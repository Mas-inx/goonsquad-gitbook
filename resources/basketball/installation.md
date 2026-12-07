# Installation

1. Extract `gs-basketball` into the server’s resources directory. Keep that folder name and the built `web/` directory.
2. Enable OneSync. Start your framework, inventory and any optional target or database resources before GS Basketball.
3. Register the six items for your inventory using the setup section below.
4. Add this to `server.cfg`.

```cfg
ensure gs-basketball
add_ace group.admin gsb.admin allow
```

5. Restart and check the console for the selected framework, inventory and storage. Join, open `/basketball` and try `/bbtutorial` or a free shoot at a court.

## Items to register

For external inventories, register `bb_hoop`, `bb_ball`, `bb_jersey`, `bb_drink`, `bb_ticket` and `bb_permit`. The package includes the item definitions and six matching icons. Use the guide for your inventory. [Inventory & Items](inventory.md)

## Storage

Use `storage = 'auto'` in `config/server.lua` for automatic selection. With oxmysql, the script creates and updates its tables at startup. If table creation is handled manually, import `install/sql/gs-basketball.sql` and use the matching table prefix. KVP storage works without a database. Keep a backup before introducing SQL to an existing KVP installation so the one-time migration can be verified.

## Replacing an earlier 1.0.0 build

Stop the resource and back up your server data and customization. Replace the runtime folder with the new `gs-basketball` folder. Merge your settings into the new `config/`, keep the new locale files and reapply any custom translations, and retain `scorePosition`, `soloPosition`, `hudOpacity` and `hudScale` in `config/ui.lua`. Copy any custom integration adapters or announcer clips you use. Restart and verify the HUD, player pickup and your inventory actions before letting players resume matches.
