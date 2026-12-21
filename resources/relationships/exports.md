# API & Exports

## Server exports

Call server exports through `exports['gs-relationships']` after the resource and the database are ready.

| Export | Arguments and result |
|---|---|
| `GetPartner(who)` | Accepts a character ID or an online numeric server ID. Returns `id`, `name`, `source`, `couple`, `since` and `stage`, or `nil` without a partner. `source` is absent for an offline partner. |
| `SetCouple(a, b, aName, bName)` | Takes two character IDs and optional character names. Returns the couple ID when linked. |
| `SetStage(id, stage)` | Takes a character ID and `dating`, `engaged` or `married`. Returns success. |
| `EndCouple(id, reason)` | Takes a character ID and an optional reason. Returns success. |
| `GetLove(id)` | Takes a character ID. Returns warmth from 0–100 and the mood `distant`, `steady`, `warm` or `glowing`. |
| `AddWarmth(id, why)` | Takes a character ID and a reason from `Config.Mood.gains`. Applies to a couple loaded in memory. |

| Local server event | Arguments |
|---|---|
| `gs-relationships:coupled` | `coupleId, idA, idB` |
| `gs-relationships:stage` | `coupleId, idA, idB, stage` |
| `gs-relationships:ended` | `coupleId, idA, idB, reason` |
| `gs-relationships:love` | `coupleId, idA, idB, warmth, mood` when a warmth gain changes the mood tier |

The client exports `Toast(text, options)` for the resource's notification UI and `IsHolding()` for the local hand-holding state.
