# Configuration & Integrations

| File | Use |
|---|---|
| `config.lua` | Framework, inventory, interaction, supplier, equipment, sales, service, ranks and command names |
| `server/config.lua` | Server-only webhook URL |
| `data/catalog.lua` | Prices, ingredients, colorways, goals and achievements |
| `data/anims.lua` | Character animations and prop choreography |
| `shared/bridge.lua`, `client/bridge.lua`, `server/bridge.lua` | Framework, inventory, target and notification adapters |
| `server/storage.lua` | SQL and JSON persistence |
| `install/items.lua` | Item definitions for your inventory |

The Source Edition excludes every packaged file from Asset Escrow, including the gameplay modules, NUI and streamed assets. The escrowed edition keeps the configuration and integration files listed above editable. Language files live in `locales/`.

## Server setup

- `Config.Framework` accepts `auto`, `qbox`, `qb`, `esx` and `standalone`.
- `Config.Inventory` accepts `auto`, `ox`, `qb`, `qs`, `lj`, `esx` and `none`. Force `none` for the built-in bag.
- `Config.Target` accepts `auto`, `ox`, `qb` and `none`. The built-in E prompt is used in `none` mode.
- `Config.Notify` selects `nui`, `ox` or `framework`. `Config.Progress` selects `nui` or `ox`.
- `Config.Storage` defaults to `auto`. It selects SQL when oxmysql is running and JSON otherwise. Keep the same backend on an existing installation to retain access to saved profiles and placements.
- `Config.Standalone.startingCash` defaults to $40,000 for a newly initialized wallet. The four default machines cost $35,000 combined. Existing wallets keep their balances.

## Lab and economy

Move the supplier with `Config.Shops.supplier.coords`. Tune equipment slots and machine timings under `Config.Bench`, `Config.Customizer`, `Config.Washer` and `Config.Dryer`. `Config.Placer` controls valid placement and equipment sharing. `Config.Service` controls NPC customer slots, patience and tips. `Config.Selling` controls sale odds, cooldowns, payout and theft recovery.

With ox_inventory, cleaning orders use per-item metadata and sale prices can reflect pair quality and condition. On other inventory adapters, the job tracks customer pairs in the work queue. Owned pairs are regular inventory items.

To add a translation, copy `locales/en.json` to a locale code such as `es.json` or `pt-BR.json`, translate the values, and keep the existing keys. Set `Config.Locale` for the default. Players can choose an installed locale with `/solelang <code>`.

Enable `Config.Webhook.enabled` and put the logging URL in `ServerConfig.Webhook` in `server/config.lua`. Keep webhook credentials out of shared config files.
