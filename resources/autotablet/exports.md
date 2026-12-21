# API & Exports

Start GS AutoTablet before any resource that uses its exports.

| Side | Export | Result |
|---|---|---|
| Client | `useTablet()` | Requests normal tablet access. The item integration uses this export. |
| Server | `GetListing(id, viewerCid?)` | Returns the formatted listing or `nil`. Pass a character identifier when viewer context is needed. |
| Server | `GetPlayerListings(cid)` | Returns the formatted listings for a character identifier. |

```lua
local listing = exports['gs-autotablet']:GetListing(listingId)
local listings = exports['gs-autotablet']:GetPlayerListings(characterId)
```

## Vehicle sold event

On the server, listen to `gs-autotablet:server:vehicleSold` to update your own records after a handover. The event supplies `listingId`, `vehicleId`, `plate`, `model`, `price`, `garage`, `seller`, `buyer` and the parties' server IDs when online.

```lua
AddEventHandler('gs-autotablet:server:vehicleSold', function(sale)
    print(('%s moved to %s'):format(sale.plate, sale.buyer))
end)
```

Edit `bridge/server/hooks.lua` for custom post-sale behavior and `bridge/server/garages.lua` for a garage adapter. The Lua integration code is included in the unescrowed release.
