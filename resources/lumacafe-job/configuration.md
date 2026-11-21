# Configuration

Settings, translations, framework and inventory bridges, and the Lua installation snippets are editable. Back up your changes before replacing the resource.

| File | What to configure |
|---|---|
| `config/config.lua` | Framework, inventory, targeting, notifications, language, sounds, effects and item metadata. |
| `config/locations.lua` | Venue ID, job name, world origin and height of each floor. |
| `config/job.lua` | Job grades and pay, the boss laptop, society income and refunds. |
| `config/products.lua` and `config/machines.lua` | Products, recipes, ingredient quantities, minigames and station positions. |
| `config/orders.lua` | Tablet menu, prices, currency, service charge, payment methods, order timers and screen placement. |
| `config/supplies.lua` | Staff supply catalog, pickup, delivery, delivery fees and receiving points. |
| `config/storage.lua` | Staff storage, slots, weight and cabinet positions. Availability depends on your inventory. |
| `config/lounge.lua` | Hookah placement, puffs, effects and cleanup. |
| `config/service.lua` | Table tablets, room and floor reservations, VIP settings, door rules and lift integration. |
| `locales/en.lua` | English interface and notifications. Copy the file to add a language and set `Config.Locale`. |

## Framework and interactions

`Config.Framework = 'auto'` looks for Qbox, then QBCore, then ESX. `Config.Inventory = 'auto'` looks for ox_inventory, qb-inventory, qs-inventory and then the framework’s inventory. `Config.Target = 'auto'` prefers ox_target, then qb-target. Built-in prompts use **E** for the main action and **G** when the station has a second action. Use `Config.Target = 'none'` to select the prompts explicitly.

## Job and finances

The default job is `luma` with six grades from Trainee to Owner. The boss laptop is in the level 1 office. For a new society account the balance starts at $0 and the venue receives 100% of sales by default. `Job.Society.orderIncome` controls the percentage. The script provisions `gs_luma_society` and `gs_luma_society_transactions` automatically. Use `install/society.sql` if the database user cannot create tables.

The shipped location already matches the map. Station layouts are relative to the origin in `config/locations.lua`. Service bookings and tables use the first enabled venue. Changing the `luma` job name changes the society account key. Keep the package’s resource folder name stable so resource-local order, supply, booking and card data remains accessible.

## Bookings and lift

`Service.Bookings` controls lead times, durations, deposits and guest-list size. `Service.Areas` defines the rooms and any associated doors or lift floors. `Service.Vip` sets the card item, durations, pricing and whether cards are bound to the holder.

With the released LUMA map, the lift continues to offer its regular destinations. The job still applies table and door rules, and sends unlisted visitors out of the configured level 2 event area during private bookings. Restricting the lift buttons themselves requires a map build exposing `SetFloorAccess`. Leave `Service.Lift.membersFloor` unset if your map build lacks that export.
