# Gameplay

## Make a wig

1. Buy a Trunk Bench and supplies at the Hair Vault near `vector4(-33.9, -146.6, 57.1, 250.0)`. Buy a Shell Basin, Bloom Dryer and Reveal Vanity for the full salon workflow.
2. Use equipment from inventory to place it. Open the designer at the bench and choose the wig, hair, lace and coloring. Start a project on a canvas block head.
3. Follow the project steps to sew, wash or dye, steam and set, cut the lace, finish and box the wig. The available steps depend on the design. Quality reflects the work, materials and choices.
4. Open the finished wig's passport to wear, gift or sell it. Removing a wig restores the character's previous hair.

## Serve clients

Open the client book with **F4** to review regulars, bookings and orders. Set up the Reveal Vanity for full-service appointments. Follow the consultation, fitting and reveal prompts, then collect the payment. Eligible walk-ins can use the standing sale at the trunk. Confirm the customer's requested style and finish to improve their experience and the sale.

## Commands

| Command | Action |
|---|---|
| `/lacemuse [tab]` | Open the main menu. Its default key is **F4**. |
| `/musewig` | Open the worn item or list your items. |
| `/muselang es` | Select a language. |
| `/musevolume 0–100` | Set local UI volume. |
| `/musecancel` | Leave a scene or screen and release its controls. |
| `/museuse` | Open the built-in inventory when active. |
| `/musegive <player id> <design> …` | Grant a finished item with the configured admin permission. |

Change commands and key bindings in `Config.Commands` and `Config.Keys`. The default admin permission is `gs-lacemuse.admin`.

```cfg
add_ace group.admin gs-lacemuse.admin allow
```
