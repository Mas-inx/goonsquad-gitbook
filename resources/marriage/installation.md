# Installation

1. Enable OneSync and configure oxmysql to connect to your MySQL or MariaDB database. Start ox_lib, oxmysql and your chosen framework, inventory and target resources first.
2. Extract the ZIP into your FiveM resources directory. Keep the inner folder named `gs-marriage` and keep its `stream/` and `web/` directories in place.
3. Register the three rings for your [inventory](inventory.md), or set `Config.Inventory = 'none'` to use the built-in ring storage.
4. Review the locations and prices in `config.lua` and add `ensure gs-marriage` after its dependencies.

```cfg
ensure ox_lib
ensure oxmysql
ensure gs-marriage
```

Place your framework and optional resources before `ensure gs-marriage` in your full start list. The resource detects them at startup. Players can open the menu with **F10** once their character loads.

## Database

The resource creates `gsm_profiles`, `gsm_marriages` and `gsm_mail` on first start. The database user needs permission to create these tables and read and write their rows. Back up all three when moving to another server. Keep character identifiers consistent across the framework, GS Marriage and GS Relationships.

In standalone mode, profiles use the player's FiveM license identifier and positive prices are waived. On supported frameworks, profiles follow the character identifier and the configured account pays for purchases.

## Optional skinned dress

The main resource includes a prop-based dress. The separate `gsm_dress` ZIP supplies the skinned version for servers with clothing-streaming support. [FiveM resource manifest documentation](https://docs.fivem.net/docs/scripting-reference/resource-manifest/#runtime-constraints)

1. Extract the dress archive into resources and keep the folder named `gsm_dress`.
2. Start `gsm_dress` before `gs-marriage`.
3. Set `Config.Outfits.clothing = true` in `gs-marriage/config.lua`, then restart GS Marriage and try the dress at the planner.

## Check the installation

Join with two characters. Buy a ring, accept a proposal, select a venue and complete the ceremony. Reconnect afterward to check the marriage, ring and certificate. If you use GS Relationships, repeat the setup with an existing courthouse-married couple and verify that planning a big wedding preserves their date.
