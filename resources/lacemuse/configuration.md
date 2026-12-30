# Configuration

Edit `config.lua` for shared gameplay and adapter settings. Keep webhook URLs in the server-only `server/config.lua`.

| Setting | Purpose |
|---|---|
| `Config.Framework` | `auto`, `qbox`, `qb`, `esx` or `standalone`. |
| `Config.Inventory` | `auto`, `ox`, `qb`, `ps`, `qs`, `lj`, `codem`, `origen`, `tgiann`, `core`, `esx` or `builtin`. |
| `Config.Target` | `auto`, `ox`, `qb` or `none` for built-in prompts. |
| `Config.Locale` and `Config.UiVolume` | Default language and UI volume. Players can override them using commands. |
| `Config.FemaleOnly` and `Config.FemaleModels` | By default, career access is limited to `mp_f_freemode_01`. |
| `Config.Shops` | Shop locations, map blips and optional map-dependent locations. |
| `Config.SharedEquipment` and `Config.Equipment` | Station access, range and automatic packing. |
| `Config.Craft`, `Config.Minigames` and `Config.Tiers` | Project limits, sewing, dye, steam and lace settings and quality. |
| `Config.Clients`, `Config.Orders` and `Config.Economy` | Walk-ins and bookings, client limits, orders and payouts. |
| `Config.Refresh`, `Config.Complaint` and `Config.Rain` | Follow-up visits, complaints and weather effects on fittings. |
| `Config.Appearance` and `Config.Wear` | Appearance adapter, wig rendering, condition and persistence. |
| `data/wigs.lua` and `data/clients.lua` | Catalog data, recipes, customer profiles and preferences. |

Use `locales/HOW_TO_TRANSLATE.md` to add translations. Leave the station and model measurements in `data/` aligned with the streamed assets.

## Wig rendering

`Config.Wear.mode = 'prop'` uses a streamed head prop and is the default. `hair` uses the streamed hair collection and requires server support for clothing streaming. Leave the mode on `prop` until the collection is verified in game. Appearance adapters are provided for illenium-appearance, fivem-appearance, qb-clothing and esx_skin. Start the active appearance resource first. `bridges/appearance_*.lua` contains the integration hooks.

The optional Curls & Pearls station presets start disabled. Set `Config.Presets.curls_pearls.enabled = 'auto'` to enable them while the map is running.
