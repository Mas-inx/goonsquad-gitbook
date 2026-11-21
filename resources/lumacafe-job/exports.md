# API & Integrations

Call these exports using the running resource name, `gs-lumacafe-job` by default.

## Server exports

| Export | Purpose |
|---|---|
| `GetProduct(id)`, `GetProducts()` | Read the resolved product for a recipe ID or access the configured products. |
| `GetOpenOrders(placeId)` | Read the public order list. Omit the venue ID to use the first location. |
| `DeleteOrder(orderId)` | Remove an open order from a trusted server integration. This does not run the staff cancellation refund flow. |
| `IsMachineBusy(id)` | Check a station by its configured ID. |
| `GetHookahs()` | Read the placed hookahs. |
| `getSocietyMoney(job)` | Get the balance of the selected venue account. |
| `addSocietyMoney(amount, message, job)` | Deposit into a venue account. |
| `removeSocietyMoney(amount, message, job)` | Withdraw from a venue account. |
| `CanUseLiftFloor(source, floorId)` | Check a player against the active booking and membership rules for a floor. Used by compatible lifts. |

Omit `job` in the society exports to use the first venue account.

```lua
local luma = exports['gs-lumacafe-job']
local orders = luma:GetOpenOrders('luma')
local balance = luma:getSocietyMoney('luma')
```

## Client exports

`IsBusy()` checks the client’s busy state. `IsUsingMachine()` checks for an active crafting machine session. `IsUsingBarTablet()` checks for an active point-of-sale tablet session.

## Callbacks

Set `Config.Consumables.onConsume(source, product, metadata)` to integrate your own handling after a finished product is consumed. The server also emits `gs_luma:server:consumed` with the player source, product ID and item metadata.

Set the optional callbacks `Orders.OnPaid(order)` or `Supplies.OnPaid(order)` in their respective configuration files to record paid orders.
