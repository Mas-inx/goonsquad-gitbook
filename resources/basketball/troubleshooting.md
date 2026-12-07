# Troubleshooting

| Symptom | What to check |
|---|---|
| Resource will not start | Confirm OneSync is enabled and the complete `gs-basketball` resource is installed. Check dependency start order. |
| Item missing or unusable | Merge the correct snippet, copy the matching icons, start the inventory before the script and check the configured item names. |
| NPC match never starts | NPCs, the coach and the referee use networked peds spawned by the designated client. Check entity lockdown and your server’s NPC policy for the court’s bucket. Human matches can run independently of NPC spawning. |
| Ranked results award no rating | Confirm there were no NPCs, the game met the minimum duration and repeat-opponent or shared-address rules did not exclude it. |
| Hoop still owed | Retry with `/bbhoop` and check inventory space. Review outstanding returns and impounds in `/bbadmin`. |
| Screens are missing or too busy | Check the arena settings and `/bbscreens`. Try text mode for a lower screen workload. |
| Data did not load in SQL mode | Check oxmysql, the configured prefix and schema permissions. The default schema is in `install/sql/gs-basketball.sql`. |

For support, include **1.0.0**, your framework and inventory, game mode, court ID, and relevant client or server errors. See [Support & Discord](../../support.md).
