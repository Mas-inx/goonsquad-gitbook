# Configuration

Public settings live in `config/config.lua`. Clients receive this file. Store upload and log credentials in private server convars.

| Setting | Default and effect |
|---|---|
| `Config.Framework` | `auto`. Use `qbx`, `qb` or `esx` to force the framework. |
| `Config.Notify` | `auto`. Use `oxlib`, `qbx`, `qb` or `esx` to force notifications. |
| `Config.Inventory` | `auto`. Override with `ox`, `qb`, `ps`, `qs` or `core` to ask the framework. |
| `Config.Open` | **F6** and `/autotablet`, with a usable item optional. Can block access while downed, cuffed or in a vehicle. |
| `Config.Money` | Bank settlement, $150 listing fee, 2.5% sale commission and $450 for seven days of promotion. Prices can range from $500 to $25,000,000. |
| `Config.Listings` | 30 days, six listings per player, up to eight photos, one required when uploads are active. |
| `Config.Offers` | 24-hour expiry, one minute between offers from the same player on a listing, minimum of 25% of the asking price. |
| `Config.Deal` | 48 hours to finish a handover. Both players must be within 12 metres when it settles. Set `proximity = 0` to disable the distance requirement. |
| `Config.Dealers` | `cardealer` and `mechanic` receive a verified badge, a 25-listing cap and waived listing fees. |
| `Config.Meetups` and `Config.Districts` | Choose the suggested meetup points and how listing locations are named. |
| `Config.Admin` and `Config.Logs` | Staff access, action-log retention, console logging and optional webhook logging. |

## Garages

By default `Config.Garage.script = 'auto'` detects a running garage. Use `/autotabletadmin bridge` to print the selected adapters in the server console. Set `script` to a supported resource name to choose one explicitly or `none` to use the framework's garage columns.

The shipped adapters cover `qbx_garages`, `qb-garages`, `esx_garage`, `jg-advancedgarages`, `cd_garage`, `qs-advancedgarages`, `op-garages`, `okokGarage`, `vms_garagesv2`, `codem-garagesv2`, `ak47_garage`, `zloma_garages`, `renzu_garage` and `lunar_garage`. The plain-column adapters and resource aliases are listed in `bridge/server/garages.lua`. Test a handover with your garage version before enabling the market.

`Config.Garage.handover` defaults to `auto` and attempts to choose an accessible garage for the buyer. To control the destination, set a public garage ID or a table with `car`, `air` and `sea` IDs. Vehicles held in impound cannot be listed or sold. Job and financed vehicles are also blocked by default.

## Photo hosting and logs

Real listing photos use `screenshot-basic` or the compatible export provided by `screencapture`. The server uploads the captures to the configured provider. If the provider is `none` or its credentials are missing, the listing flow uses generated vehicle artwork.

Choose `discord`, `fivemanage` or `none` in `Config.Photos.provider`. Add the matching credential in `server.cfg` and use a separate webhook for logs if desired.

```cfg
set autotablet_photo_webhook "<private photo webhook URL>"
set autotablet_fivemanage_token "<private image API token>"
set autotablet_log_webhook "<private log webhook URL>"
```

Use private `set` convars. If you require stored vehicles with `Config.Listings.requireGaraged = true`, either set `minPhotos = 0` or confirm that your garage leaves parked vehicles available for the in-game camera.
