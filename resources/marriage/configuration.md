# Configuration

Edit `config.lua` and restart GS Marriage after changing it.

| Setting | What it controls |
|---|---|
| `Config.Framework` | `auto`, `qbox`, `qb`, `esx` or `none`. |
| `Config.Inventory` | `auto`, `ox`, `qs`, `qb`, `esx` or `none`. |
| `Config.Target` | `auto`, `ox`, `qb` or `none`. `none` enables **E** prompts. |
| `Config.Money` | The framework account charged. Defaults to `bank`. |
| `Config.Keys` | **F10** for menu, **Y** to accept and **N** to decline by default. Players can rebind these in FiveM's key bindings. |
| `Config.Age` | Default minimum character age is 18. When a birth year is unavailable, the optional in-game confirmation is used. |
| `Config.RequireDating` | When GS Relationships is running, proposals default to the player's current partner. |
| `Config.Rings` | The three ring tiers, item names and prices. Keep item names in sync with the inventory configuration. |
| `Config.Jeweller`, `Config.Planner`, `Config.Court` | Staff ped, location, heading and map blip for each desk. |
| `Config.Propose` | Proposal answer time and cooldown in seconds. |
| `Config.Venues` and `Config.VenueAnywhere` | Preset venues, their heading and price, and whether couples can use their current location. |
| `Config.Wedding` | Scheduling choices, guest capacity, seating, invite radius mode, cleanup time, and ceremony and reception effects. |
| `Config.Decor` | The decoration limit, purchasable prop catalog, categories and prices. |
| `Config.Outfits` | Dress looks, suit components, footwear and the optional skinned clothing pack. |
| `Config.Surname` | Allow surname changes, set their price and decide whether custom surnames are available. |
| `Config.Divorce` | Filing fee and the number of real days before the filing partner can finish alone. |
| `Config.Anniversaries` | Reminder milestones in real days. |

## Venues and guests

The default venues are the beach, vineyard, museum and garden. For a custom site, stand where you want the ceremony and choose the current-location venue option. Leave room for the aisle, seats and reception props. Check the heading and walk the route before opening the venue to guests.

Players can schedule a ceremony 10, 30, 60 or 120 minutes ahead by default. With `Config.Wedding.guestInvites = 'online'`, the invite picker shows online players. Set it to `near` to limit the picker to nearby players. The default guest cap is 60.

## Languages and adapters

Translated strings are in `locales/`. The resource uses the locale selected by ox_lib. The editable bridges are `shared/bridge.lua` for adapter selection, `client/bridge.lua` for targets and clothing integration, and `server/bridge.lua` for identity, inventory, money and character names.
