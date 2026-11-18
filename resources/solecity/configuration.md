# Configuration & Integration

Keep the resource name `gs-solecity`. Edit the integration files as needed and restart the resource after changes.

| File | Settings and behavior |
|---|---|
| `client/doors.lua` | Door positions, IDs and native automatic entrance settings. See [Doors](doors.md). |
| `client/dui_media.lua` | Display range, texture names, page assignments and screen sizes. |
| `client/site.lua` | Local prop hides and collision selection for the block. |
| `server/swirlz.lua` | Detects the neighboring map from its streamed metadata and reports collision conflicts at startup. |

## Animated displays

Three poster textures and two banner textures are replaced while a player is within **95 m** of the shop center. They release after the player moves beyond **110 m**. The original textures show while the pages are inactive. The `start` page parameter staggers neighboring displays.

To supply a clock for frame-by-frame renders, trigger the local client event with a time in seconds each frame.

```lua
TriggerEvent('gs-solecity:posterClock', seconds)
```

When clock messages stop, the display driver resumes game time. The event is local to the client running the render.

## Site assets

The resource streams edited block collision, occlusion, and exterior models under `stream/`. The lot logic selects one of the two supplemental collision placements using the neighboring ground model. Keep both placements and their archetype together. Other edits to the same block may need a map merge. See [Troubleshooting](troubleshooting.md).
