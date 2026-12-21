# Installation

1. Enable OneSync and configure oxmysql to connect to your server's MySQL or MariaDB database. Start ox_lib, oxmysql, one supported framework, and your garage before GS AutoTablet. Start your inventory and screenshot resource first if you use them.
2. Make sure the framework's vehicle schema exists. Qbox and QBCore use `player_vehicles`. ESX uses `owned_vehicles`. On Qbox, use `qbx_vehicles` for transfers through its ownership API when available.
3. Unzip the package into your resources directory. Keep the inner folder named `gs-autotablet` and keep `web/dist` and `sql` in place.
4. Configure the optional [tablet item](inventory.md) or [photo hosting](configuration.md#photo-hosting-and-logs). Add the resource after its dependencies in `server.cfg`.

```cfg
ensure gs-autotablet
```

5. Start the resource and look for `schema ready` and the adapter summary in the server console. Join with a loaded character and open the tablet with **F6** or `/autotablet`.

## Database

The resource applies `sql/gs-autotablet.sql` at startup. The database account needs permission to create and update the marketplace tables, inspect the framework's schema, and read and update vehicle ownership. Older AutoTablet installs may also need permission to alter the listing's vehicle ID column. Back up the `autotablet_` tables and the framework's player and vehicle tables before migrating a server. The item SQL for the default ESX inventory is separate. See [Inventory & Items](inventory.md).

## Check before opening the market

List a test vehicle with one player, open the listing from another, send and accept an offer, and confirm the handover together. Check both balances, the new owner of the plate and whether the buyer can retrieve the vehicle from the expected garage. Restart the resource and verify the sale is still recorded. Test photo uploads and item access separately if enabled.
