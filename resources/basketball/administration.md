# Administration

Grant `gsb.admin` to the appropriate ACE principal in `server.cfg`. The bridge can also authorize its configured framework groups and the explicit player IDs in `config/server.lua`.

Use `/bbadmin` to inspect live games, players, ranked bans, seasons, court ownership, active hoops, settings and refund records. **Settings → HUD** changes score and solo placement, panel opacity and HUD scale during play. Production shortcut commands include `/bbstop <game-id>`, `/bbgive <player> <item-key> [count]`, `/bbban`, `/bbunban`, `/bbbadge`, `/bbrefund`, `/bbseason`, `/bbowner` and `/bbhoops`. Ranked bans leave ordinary play available and exclude the player from ranked results.

Keep finance and admin webhooks in `config/server.lua`. Review pending refunds and uncertain records in the Money section after an interrupted transaction.
