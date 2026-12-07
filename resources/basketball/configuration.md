# Configuration

| File | What to configure |
|---|---|
| `config/config.lua` | Controls, gameplay, NPCs, ranked rules, money, portable hoops, stadium access, screens and replay. |
| `config/platform.lua` | Framework and inventory selection, registered item names, teams, progression and court ownership. |
| `config/cosmetics.lua` | Jerseys, headbands, team colors and clothing behavior. |
| `config/courts.lua` | Existing court locations, hoop coordinates, surface sizes and three-point lines. |
| `config/stadium.lua` | Allowed designer props, surfaces and arena fittings. |
| `config/ui.lua` | Interface scale, volume, currency and key settings. |
| `config/server.lua` | Storage, admin IDs and webhook settings. Keep this file on the server. |
| `config/locales/<language>/` | Translations. Select the language with `Config.General.locale`. |

## Framework and targeting

Automatic detection supports Qbox, QBCore, ESX and standalone. Set `Config.Bridge` explicitly when multiple providers are installed. Hoop targeting supports ox_target and qb-target. Default local action keys are **G**, **H** and **X**. `Config.Bridge.keysWithTarget` controls whether key prompts remain available with targeting.

The built-in inventory and custom inventory adapter live in `bridge/inventory/custom.lua`. Set `Config.Bridge.inventory = 'custom'` when wiring your own adapter. For a standalone economy, implement the money methods in `bridge/frameworks/standalone_sv.lua` and enable its money support. The default standalone setup has no economy.

## Rankings and money

Eligible ranked games update rating, tiers and leaderboards. Games with NPCs do not count toward rating. Short games, repeated opponents and shared endpoint addresses can reduce or block ranked credit. `Config.Ranks.sameIp` controls the shared-address rule, which can affect households, local test clients and servers behind a shared UDP proxy.

Use `Config.Money.enabled` to control in-game stakes and bets and `Config.Money.bets.enabled` for side bets. Access the ledger and refund tools in `/bbadmin`. A transaction interrupted between the framework balance change and its ledger confirmation may need admin review.

## HUD layout

Change these defaults in `config/ui.lua` or use **Settings → HUD** in `/bbadmin` to apply them to players live.

| Setting | Default | Values |
|---|---|---|
| `scorePosition` | `top-center` | `top-left`, `top-center`, `top-right` |
| `soloPosition` | `top-left` | `top-left`, `top-center`, `top-right` |
| `hudOpacity` | `0.78` | `0.30` to `1.00` |
| `hudScale` | `1.00` | `0.60` to `1.50` |

## Languages

The resource loads `game.json`, `platform.json`, `ui.json` and `arena.json` for the selected language. To add a language, copy `config/locales/en` into a folder named for the language code and set `Config.General.locale` to that code. Translate the values and preserve the keys and placeholders such as `{name}` and `%s`. Missing translations fall back to English. Arabic and related supported right-to-left language codes switch the layout direction automatically.

## Announcer and visuals

Captions are enabled by default. To add voice lines, set `Config.Announcer.voicePath = 'web/sound/announcer/'`, put the OGGs in that folder, and add `'web/sound/announcer/*.ogg'` to `files` in `fxmanifest.lua`. Use these basenames: `ann_three`, `ann_dunk`, `ann_oop`, `ann_block`, `ann_steal`, `ann_ankle`, `ann_buzzer`, `ann_quarter`, `ann_overtime`, `ann_win`, `ann_foul` and `ann_timeout`. Missing clips are skipped.

`/bbscreens full|text|off` changes a player’s screen preference. `Config.Arena.screens` sets the highest screen mode the server offers.
