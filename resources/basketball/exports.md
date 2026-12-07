# API & Exports

Set a dependency on `gs-basketball` in integrations that need the exported API at startup.

## Server exports

| Export | Use |
|---|---|
| `GetProfile(player)` and `GetRank(player)` | Get an online player’s profile or running season rank. |
| `GetTeam(teamId)` and `GetPlayerTeam(player, kind)` | Read a team or a player’s duo or squad. |
| `GetLeaderboard(kind, period, limit)` | Read a player, duo or squad leaderboard for `week`, `season` or `all`. |
| `GetCourts()` and `GetCourtOwner(courtId)` | Read the courts and ownership. |
| `GiveHoop(source)` | Grant a portable hoop through the selected inventory. |
| `AddBadgeProgress(player, badge, amount)` and `IsRankedBanned(player)` | Award badge progress or check ranked eligibility. |
| `IsInGame(source)` | Check if a player is in a game. |
| `StartGame(rules, players, courtId)` and `EndGame(id, reason)` | Start or stop a match from a server integration. |

Server lifecycle events include `gsb:game:created`, `gsb:game:started`, `gsb:game:score`, `gsb:game:stat` and `gsb:game:ended`. Read `Player(source).state.gsbGame` or `gsbHoop` for active game and hoop state.

## Client exports

Use `IsInGame()`, `OpenMenu(tab)`, `OpenScores()` and `IsCarryingHoop()` in client integrations. Clothing scripts can check `IsWearingKit()` before saving a player’s appearance so a temporary basketball kit stays temporary.
