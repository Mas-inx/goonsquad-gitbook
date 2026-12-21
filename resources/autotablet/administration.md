# Administration

Staff can open the Admin panel with `/autotabletadmin` or the tablet's Admin menu entry. Access can come from `Config.Admin.ace`, permission to run the configured command or a framework group in `Config.Admin.groups`. The default framework groups are `god`, `superadmin` and `admin`. Grant these permissions only to staff who should manage the market.

```cfg
add_ace group.admin autotablet.admin allow
```

The panel supports removing, restoring, featuring and extending listings, cancelling incomplete handovers, issuing market bans, lifting bans and reviewing staff activity. Removing a listing lapses its offers and cancels an open handover. The seller sees the staff reason when they reopen the tablet.

| Command | Purpose |
|---|---|
| `/autotabletadmin remove <listing id> <reason>` | Take a listing off the market. |
| `/autotabletadmin restore <listing id>` | Restore a removed listing. |
| `/autotabletadmin ban <citizen id> <hours> <reason>` | Ban the character and remove their listings. Use `0` hours for a permanent ban. |
| `/autotabletadmin unban <citizen id>` | Lift a marketplace ban. |
| `/autotabletadmin give <player id>` | Add a tablet item to a connected player's inventory. |
| `/autotabletadmin sweep` | Run expiry and cleanup now. |
| `/autotabletadmin bridge` | Print detected integrations to the server console. |

Run subcommands from the server console without the leading slash. Staff actions are stored in `autotablet_admin_log` and can be mirrored to the configured log webhook. The default retention is 90 days.
