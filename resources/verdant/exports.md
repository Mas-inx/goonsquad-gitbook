# API & Exports

## Server exports

Call these from a server script with `exports.gs_verdant:ExportName(...)`.

| Export | Result |
|---|---|
| `GetGrowStations()` | Snapshot keyed by grow station ID |
| `GetPlacedEquipment()` | List of equipment IDs, kinds and placement data |
| `GetShopStock()` | List of stocked shop products |
| `AddShopStock(productId, strainId, qty, quality)` | Adds stock to a configured stocked product. Returns a boolean. Use a product ID from `Shop.Products` and a strain ID from `config/strains.lua` where applicable. |
| `getSocietyMoney()` | Society balance, or `nil` until the account is ready |
| `addSocietyMoney(amount, message)` | Credits the society account and returns success |
| `removeSocietyMoney(amount, message)` | Debits the society account if funds are available and returns success |

The server emits `gs_verdant:server:equipmentPlaced` and `gs_verdant:server:equipmentRemoved` locally with `source, equipmentId, kind`.

## Client exports

| Export | Result |
|---|---|
| `IsRolling()` / `IsSmoking()` | Whether that activity is active |
| `GetHighLevel()` | Current in-game effect intensity, 0–100 |
| `SetHighLevel(level, effect)` | Sets the local effect level and optional effect key from `Smoking.Effects` |
| `GetStationState(id)` | Known grow or processing state for that equipment ID |
| `IsUsingVerdantScreen()` | Whether the player is using an interactive Verdant screen |
| `IsPlacing()` | Whether equipment placement is active |
