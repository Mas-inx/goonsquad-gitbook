# Gameplay

## Make and wear a bag

1. Buy a Trunk Bench and materials from Arm Candy Supply. Use equipment items from inventory to place stations. The shop is in Rockford Hills, near `vector4(-715.35, -161.85, 35.99, 127.0)`.
2. Open the designer at the trunk and pick a shape, leather, lining, color and hardware. Some choices unlock with career rank.
3. Cut, stitch and fit hardware. Add plating or a stamp when available, then finish and inspect the bag. The step scores feed into the finished grade.
4. Use the finished item to see its card and wear it. The card also handles repair, storage, gifts and player sales. Empty the stash before making a sale.

## Build a business

Open the app with **F3**. Use it to review orders, track Hype, manage limited editions and view the ledger. Wearing a bag can draw street reactions and buyer interest. The weekly trend and bag condition affect offers.

Runway shows unlock at rank 4 by default. Select eligible bags in the app and invite guests if desired. The show runs in its own session with models, an audience and bidders. One player can host the show.

## Commands

| Command | Action |
|---|---|
| `/armcandy [tab]` | Open the main menu. Its default key is **F3**. |
| `/acbag` | Open the worn item or list your items. |
| `/aclang es` | Select a language. |
| `/acvolume 0–100` | Set local UI volume. |
| `/accancel` | Leave a scene or screen and release its controls. |
| `/acinv` | Open the built-in inventory when active. |
| `/acgive <player id> <design> …` | Grant a finished item with the configured admin permission. |

Change commands and key bindings in `Config.Commands` and `Config.Keys`. The default admin permission is `gs-armcandy.admin`.

```cfg
add_ace group.admin gs-armcandy.admin allow
```
