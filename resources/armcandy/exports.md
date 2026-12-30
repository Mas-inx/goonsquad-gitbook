# API & Exports

Start `gs-armcandy` before a resource that calls these exports.

| Side | Export | Result |
|---|---|---|
| Server | `GetBag(serial)` | Reads the bag record for a serial number. |
| Server | `GiveBag(source, shape, score, leather, color)` | Grants a finished bag and returns its serial on success. |
| Server | `AddHype(source, amount)` | Adjusts the player's Hype. |
| Client | `OpenApp(tab)` | Opens the career app. |
| Client | `OpenBagCard(serial)` | Opens a bag's card. |
| Client | `GetHype()` | Returns the local player's Hype and tier. |
| Client | `GetWornBag()` | Returns the worn bag's serial number when present. |
