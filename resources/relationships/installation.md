# Installation

1. Enable OneSync and configure oxmysql to use your server database. Start ox_lib, oxmysql, your framework and your inventory before GS Relationships.
2. Install the inventory items and icons for your active inventory. See [Inventory & Items](inventory.md).
3. Extract the archive into your server's resources directory. Keep the folder named `gs-relationships` and keep its `stream/` and `web/` directories together.
4. Add the resource to `server.cfg` after the dependencies and optional target or voice provider.

```cfg
ensure gs-relationships
```

Qbox, QBCore and ESX are detected from their running resources. The bridges use the character ID supplied by the active framework, so relationships follow characters when a character selector uses the framework's standard identifiers. See [Configuration](configuration.md) for manual adapter settings.

## Database

On the first start, the resource creates `gsl_profiles`, `gsl_couples`, `gsl_inbox`, `gsl_canvases`, `gsl_memories` and `gsl_gifts`. The database account needs table creation rights on the first start as well as permission to read and write those tables. Back up all six tables when moving the resource to another server.

## Check the installation

- Join with two characters, open Together near each other and accept a relationship request.
- Open the band on both clients. Try a paired interaction, send a note and start a canvas together.
- Buy a gift at a florist. Test a hand delivery with your inventory provider and a courier order with your partner.
- Reconnect with the same characters and confirm the relationship, keepsakes and settings persisted. Test switching characters if your server supports it.
