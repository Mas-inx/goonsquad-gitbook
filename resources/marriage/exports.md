# API & Exports

Start `gs-marriage` before resources that call its exports.

| Side | Export | Result |
|---|---|---|
| Client | `OpenMenu()` | Opens the relevant Marriage menu for a loaded character. |
| Client | `InScene()` | Whether a paired scene is active for the local player. |
| Server | `GetSpouse(who)` | Returns `id`, `name`, `source`, `stage` and `marriedAt`, or `nil`. During an engagement, `stage` is `engaged`. |
| Server | `IsMarried(who)` | Returns whether the character has an active marriage. |

For server exports, `who` is a character identifier or a connected player's numeric server ID. The partner's `source` is available when they are online.

```lua
local partner = exports['gs-marriage']:GetSpouse(source)
local married = exports['gs-marriage']:IsMarried(source)
```

## Server events

| Event | Arguments |
|---|---|
| `gs-marriage:engaged` | `marriageId, a, b` |
| `gs-marriage:married` | `marriageId, a, b` for a new marriage |
| `gs-marriage:ended` | `marriageId, a, b, reason` |
| `gs-marriage:surname` | `characterId, surname` |

The `a` and `b` arguments are character identifiers. Use the surname event to refresh records in integrations that cache character names, and the client bridge's `Bridge.outfitChanged(on)` hook to integrate temporary wedding clothes with a clothing resource.
