# Troubleshooting

| Symptom | Check |
|---|---|
| The storefront still shows demo props | Start `gs-verdant-map` before `gs_verdant`. Check both names and whether the business script completed startup. |
| Items fail to grant or won't open a menu | Verify the active inventory in the startup log, merge all 19 item definitions, then restart the inventory followed by Verdant. Test with a usable item such as rolling papers. |
| Strain and quality data disappear | Confirm your inventory preserves per-item metadata and that Verdant selected the intended adapter. Native ESX inventory uses fallback data. |
| The terminal says too many supply orders are waiting | Collect the ready orders from the receiving bay through the green door at the east end of the basement corridor. Confirm `Supplies.Crate.pos` matches the receiving bay and that your inventory has room. |
| Staff cannot open a door or terminal | Verify their `verdant` job and grade against `Job.Permissions`. If an external door controller manages the door, configure permissions there. |
| The office menu is missing for the Owner | Check `Job.BossMenu.enabled` and the grade's boss flag. With the shipped ESX SQL, grade 3 is named `boss`. |
| Equipment placement shows a red outline | Use the basement rooms with a Manager or Owner, then check the on-screen reason. Doorways, nearby equipment and required working space all affect placement. |
| A distant machine screen is on standby | Move closer. The script gives the nearest machines priority on the shared live screen atlas. |
| The business account is unavailable | Check the oxmysql connection, enable `Job.Society` and confirm the two society tables exist. |
| Smoking or rolling animations are missing after updating | Start from the 1.0.2 `config/smoking.lua` and merge your settings. Check the `paper`, `anims` and `fx` sections. |
| A server migration reset placements or stock | Restore the resource KVP backup for `gs_verdant`. Restore the MySQL backup for society balances and transaction history. |

For support, include the startup log, framework, inventory and target provider, plus the exact interaction you attempted. [Goonsquad Studios support](../../support.md)
