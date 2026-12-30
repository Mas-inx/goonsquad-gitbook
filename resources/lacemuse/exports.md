# API & Exports

Start `gs-lacemuse` before a resource that calls these exports.

| Side | Export | Result |
|---|---|---|
| Server | `GetWig(serial)` | Reads the wig record for a serial number. |
| Server | `GiveWig(source, wig, quality, color)` | Grants a finished wig and returns its serial on success. |
| Client | `OpenBook(tab)` | Opens the client book. |
| Client | `OpenPassport(serial)` | Opens a wig passport. |
| Client | `GetWornWig()` | Returns the worn wig's serial number when present. |
| Client | `GetWigMode()` | Returns the active `prop` or `hair` mode. |
| Client | `SetWigOnPed(ped, wig)` | Applies the wig design to a ped. In prop mode the model loads asynchronously. |
