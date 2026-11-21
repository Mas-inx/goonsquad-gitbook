# Installation

## 1. Install the dependencies

Install the [LUMA map](../lumacafe/installation.md), enable OneSync and configure oxmysql with your server database. Start your framework, inventory and preferred target resource before the job.

## 2. Install the inventory items

| Inventory setup | Item definitions |
|---|---|
| ox_inventory | Merge the entries in `install/items_ox_inventory.lua` into the table in `ox_inventory/data/items.lua`. |
| QBCore-style inventory | Merge the entries in `install/items_qb_core.lua` into your active shared item list, commonly `qb-core/shared/items.lua`. |
| Database-backed ESX inventory | Import `install/items_esx.sql` if its columns match your installation. Adapt the column list to your schema if needed. |

Copy `install/images/` into the active inventory’s image directory. If you use the supplied PowerShell or Bash helper, give it that directory as an explicit destination. With an inventory that does not support per-item metadata, set `Service.Vip.enabled = false` in `config/service.lua`.

## 3. Set startup order

Copy the `gs-lumacafe-job` folder to your server’s resources directory. Add these lines after your framework, inventory and optional target entries. Keep oxmysql started ahead of any framework that requires it.

```cfg
ensure gs-lumacafe
ensure gs-lumacafe-job
```

The script registers the `luma` job on startup where supported. If the job fails to register, use your framework’s block from `install/jobs.lua` or import `install/esx.sql`, then restart the framework and job. If you already have a `luma` job, check its grades before assigning staff. With the manual ESX SQL, grade 5 is the boss grade.

## 4. Check the venue

- Assign one character to `luma` and another character to a boss grade.
- Place a paid counter order as a guest. Complete it as staff, then collect it at the tablet’s pickup tray.
- Place a dine-in order and verify that staff can carry it to the correct table.
- Open the office laptop, check the Finances tab and try an active reservation with a guest.
- Restart the job on a quiet server and check that pending bookings and society balances are still available.
