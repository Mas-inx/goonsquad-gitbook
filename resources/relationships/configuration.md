# Configuration

The release keeps `config.lua`, `shared/bridge.lua`, `client/bridge.lua`, `server/bridge.lua` and `install/items.lua` editable through Asset Escrow. Locale JSON and wallpapers can be edited in their shipped folders.

| Setting | Options |
|---|---|
| `Config.Framework` | `auto`, `qbox`, `qb` or `esx` |
| `Config.Inventory` | `auto`, `ox`, `qb`, `qs`, `esx` or `none` |
| `Config.Target` | `auto`, `ox`, `qb` or `none`. Use J for Together and E at NPCs with built-in prompts. |
| `Config.Money` | `bank` or `cash` for purchases and courthouse fees |
| `Config.Keys` | Together, band, request, cancel and hand squeeze defaults |
| `Config.Age` and `Config.Couple` | Minimum character age, confirmation when no birth date is available, request cooldown and memory restoration window |
| `Config.Touch`, `Config.HandHold` and `Config.Menu` | Partner-only rules, distance, walk pace, per-move target entries and camera settings |
| `Config.Gifts`, `Config.Dates` and `Config.Courthouse` | Gift prices, florist locations, date spots, duration, courthouse location and fees |
| `Config.Location`, `Config.Sos`, `Config.Care` and `Config.Presence` | Sharing duration, check-in hints and presence behavior |
| `Config.Canvas` and `Config.Mood` | Drawing limits and relationship warmth gains, decay and thresholds |

## Voice and marriage

The **Talk** feature uses pma-voice and `Config.Talk.channelBase`. Start pma-voice before GS Relationships if you offer partner calls. The other band features work without it.

The built-in courthouse provides marriage and divorce for partners who visit the clerk together. It steps aside when `gs-marriage` is running. Set `Config.Courthouse.enabled = false` to disable the built-in clerk. See [API & Exports](exports.md) for integrating another server workflow.

## Languages and wallpapers

Set the desired ox_lib locale in `server.cfg`, for example `setr ox:locale pt-br`. The shipped keys are `en`, `de`, `es`, `fr` and `pt-br`. When translating, copy `locales/en.json`, keep the keys and `%s` placeholders, and edit the text. Restart the resource to load changes.

Place your portrait wallpaper in `web/wallpapers/` and add its filename to `Config.Band.wallpapers`, for example `'our_city.png'`. WebP, PNG and JPG are supported. The reference size is 580 × 660 pixels. Add a key such as `"wall_our_city": "Our city"` to the locale if you want a custom title.
