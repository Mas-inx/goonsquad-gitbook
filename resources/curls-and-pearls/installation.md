# Installation

1. Extract the release archive into your server's resources directory and keep the inner folder named `gs_curls-and-pearls`.
2. Keep the complete `stream/` directory and the bundled `gsfs_timecycle.xml` with the resource.
3. Add the following line to `server.cfg`.

```cfg
ensure gs_curls-and-pearls
```

4. Restart and reconnect. The front entrance is near `vector3(120.83, -158.66, 55.02)` in Hawick, on the lot formerly occupied by Lârse & Elbö.

The map uses FiveM's built-in streaming and client scripts. Servers can add their own salon gameplay and door-lock integration.

## First run

- Drive around the block and through the customer parking area. Check the sidewalk, driveway, lot and rear approach for overlaps or invisible collision.
- Walk through both sets of public doors and visit the showroom, styling bar, fitting lounge, all six booths, office, stockroom and restrooms.
- Approach the curtains from either side and watch the centerpiece display. Check interior and exterior visibility during daylight and at night.
- If you use a lock manager, test a managed door from two clients before giving staff access.

The remapped site uses the files in `stream/vanilla_cut/` together with the site's client script. Keep them with the resource. See [Troubleshooting](troubleshooting.md) if you also run a map that edits this block.
