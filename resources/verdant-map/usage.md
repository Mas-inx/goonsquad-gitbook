# Lift & Storefront

## Ride the lift

1. Use **Call lift** on the landing panel next to the doors. With built-in prompts, use **E** and follow the displayed options.
2. Step into the car and choose **Use lift panel**. Click a floor on the touchscreen or select a destination from the interaction options. **Open** and **Close** on the touchscreen control the doors when the car is stopped.
3. Step out when the doors open. The hall displays report the car's position and travel direction.

The lift connects **G (retail)** and **1 (mezzanine)**. Reach the basement by stairs. The car state is shared across clients near the venue.

## Storefront handoff

With the map alone, three display tablets and a staff terminal appear at the retail counter. Interacting with a device or an available basement prompt shows information about the optional business script. The **Open Store** button opens the Goonsquad Studios store in the player's browser.

When `gs_verdant` starts, the map removes the display props and prompts so the business script can place its interactive devices. The display props return after the business script stops. Use the default resource names for the standard setup.

## Lift export

Server scripts can call `exports['gs-verdant-map']:GetLift()` to read `floor`, `phase`, `target` and `to`. Floor values are one-based indices. `target` and `to` may be absent when the car has no selected destination or active trip.
