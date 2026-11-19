# Adding Vehicles

GS Vehicle Designer ships with no cars. For editable vehicles, add them to `vehicle_templates/` and follow the conversion steps below. For purchased packs protected by FiveM Asset Escrow, follow [Escrowed Vehicles](#escrowed-vehicles).

---

## 1. Drop In Templates

Everything goes under:

```text
gs-vehicledesigner/vehicle_templates/
```

Three layouts are accepted and can be mixed freely in the same folder:

| Layout | Description |
|---|---|
| A whole car pack | Copy the pack in as-is. Its existing `stream/` and `data/` structure works unchanged. |
| A single vehicle resource | Copy the resource folder in. |
| A per-model folder | `vehicle_templates/<model>/` holding the model's `yft`, `_hi.yft`, and `ytd` next to its meta files. |

A model is discovered when some `vehicles.meta` in the tree declares it **and** the matching `<model>.yft` plus `<txdName>.ytd` exist somewhere in the tree. The folder depth and organisation do not matter.

Use readable, unencrypted source models. The converter reads and rewrites their binary data. Display-name Lua files are also read during discovery. See [File Layout](configuration.md#file-layout) for the escrow exclusions used when packaging vehicle assets.

Tuning-part YFTs, wheel YDRs, animation YCDs, `+hi` YTDs, and other shared assets found alongside a model are carried along verbatim, so a pack's cars keep their mods and wheels.

---

## 2. Restart Twice

On the first boot after new templates appear, the resource scans, converts, and writes the generated assets. It then prints:

```text
==========================================================
[gs-vehicledesigner] New vehicle assets were materialised.
Restart the server for the vehicles to take effect.
(Subsequent restarts will be instant - no action needed.)
==========================================================
```

Restart once more so FiveM streams the newly written files.

Heavy conversion runs after startup completes, so the resource boot itself is not blocked and the server keeps sending heartbeats while vehicles are processed.

---

## What Gets Generated

Per vehicle, the resource writes inside its own folder:

| Path | Contents |
|---|---|
| `stream/<model>/` | Converted `yft`, `_hi.yft`, and `<txd>.ytd`, plus the pack's extra streamables |
| `data/<model>/` | `vehicles.meta`, `handling.meta`, `carvariations.meta`, `carcols.meta`, and `signature.json` |
| `uv_output/<model>/` | The NUI preview YFT and the semantic design guide image |
| `data/vehicles.json` | The designer catalog, with per-model labels and semantic region data |

Nothing is written back into `vehicle_templates/`. Your source files are left untouched.

---

## How Conversion Works

Every paint material on the vehicle (`vehicle_paint1` through `vehicle_paint4`) is converted so it can carry a livery texture, injecting a UV1 channel where the mesh lacks one. Generated models reserve native livery index **0** for plain paint. The 16 live finishes use native indices **1–16**.

All faces are projected into one **fixed semantic layout** — left, right, top, underbody, front, and rear regions that are identical on every vehicle. This is what makes a design's placement predictable: a stripe drawn across the door of one car lands in the same part of the canvas on every other car.

UV0 and all other vertex data are preserved byte-for-byte and validated after conversion. Models that carry their paint geometry in a linked tuning assembly can use that assembly for conversion and the Studio preview. Equip the corresponding tuning option on the vehicle to display its finish in game.

A newly imported model with zero convertible paint geometry is reported and skipped so compatible models can deploy. Failures affecting deployed models preserve the existing pack.

---

## Content Signatures

Each converted vehicle carries a content signature at `data/<model>/signature.json`. On every later boot the resource compares signatures and skips anything unchanged, so restarts after the first materialisation are effectively instant.

- Changing a template reconverts only that vehicle.
- Removing a template sweeps its generated assets on the next rebuild, provided at least one valid template remains. If discovery finds no vehicles at all, generated files and the catalog are left untouched; missing templates still make database pool entries stale and prevent new slot allocation.
- The published designs and pool row for a removed vehicle are preserved, so they come back intact if the template returns.

---

## Live Slots

Each model gets 16 live finish slots. Publishing a design claims the first free slot; deleting a design releases it. There is no separate unpublish action.

Occupancy combines the bitmap in `gs_vehicledesigner_pool_vehicles` with every design that still has a slot assigned. Allocation and release are database operations, with no disk writes and no restart. Keep `SlotCapacity = 16`; changing that config value alone does not resize the allocator.

Check occupancy from the server console:

```text
gsvd_pool_status
```

```text
[gsvd][pool] 3 provisioned vehicle(s):
  viper: 14/16 slots free
  supra19: 0/16 slots free (LOCKED)
  gtr: 16/16 slots free
```

---

## Series Clones

When a vehicle **and** every existing clone of it are fully occupied, the next rebuild automatically provisions a **series clone**: a fresh spawnable copy named `<model>_2`, then `_3`, and so on, each with its own 16 live slots.

Series clones retain the converted geometry and use their own shader texture references and texture dictionary. This lets finishes on a clone render independently from the original model.

A clone is an independent spawn code. Designs published on `viper_2` fit `viper_2` vehicles, not `viper`. In the studio catalog a clone inherits its base label as *"<Label> (Series 2)"*.

Force one at any time without waiting for the slots to fill:

```text
gsvd_expand viper
```

Clones follow their base template's lifecycle: they re-materialise when the base changes and are swept when the base template is removed.

---

## Console Commands

All of these are restricted commands. Grant them as shown in [Installation](installation.md#9-permissions).

| Command | Purpose |
|---|---|
| `gsvd_rescan` | Rescan `vehicle_templates/` and sync the catalog, without converting |
| `gsvd_rebuild_pool` | Rescan and run a full materialisation pass |
| `gsvd_pool_status` | Print per-model slot occupancy and lock state |
| `gsvd_expand <model>` | Force-mint the next series clone for a model and materialise it |

---

## Pre-Materialising Offline

The same pipeline runs outside FiveM, which is useful for preparing a build before shipping it to a live server. From the resource folder:

```bash
npm run pool:rebuild
```

To scan and report without converting anything:

```bash
npm run pool:scan
```

Install the tool dependencies with `npm ci` before running either command. Both use the same discovery and materialisation code as the server, with no FiveM or database required. Offline rebuilds preserve existing on-disk clones but do not allocate new ones from database occupancy.

Ship `vehicle_templates/` together with the generated `stream/`, `data/`, and `uv_output/` folders if preparing a populated installation. The live boot still scans and synchronizes the database, but skips conversion when signatures match. Keep the original templates available: new slot allocation and future rebuilds depend on them.

---

## Escrowed Vehicles

Vehicle Designer can use a compatible, existing livery slot on an escrowed model. Keep the original licensed pack installed as its own resource, including its `.fxap`, manifest, metadata, and streamed files. Use `vehicle_templates/` for editable source models only.

1. In `server.cfg`, put `ensure my_purchased_pack` before `ensure gs-vehicledesigner`. Replace `my_purchased_pack` with the pack's actual resource name.
2. Run `gsvd:nativecheck` from the server console. Open `gsvd-native-compatibility.json` in the Vehicle Designer resource folder and find the car by spawn name. The report lists candidate textures and suggests a livery method. Confirm the actual slot-to-texture mapping with the vehicle creator. A name like `mycar_sign_3` alone is insufficient to determine the slot index.
3. In `shared/config.lua`, leave `NativeLiveries.enabled` set to `true`. Inside the existing `NativeLiveries.vehicles` table, add an entry for the vehicle. Replace the example spawn name, resource, method, index, and texture name with the values for your car.

   ```lua
   ['mycar'] = {
       resource = 'my_purchased_pack',
       reserved = true,
       liveryMethod = 'livery', -- use 'mod48' for a slot in mod slot 48
       slots = {
           { liveryIndex = 2, textureTxn = 'mycar_sign_3' },
       },
       -- guide = 'templates/mycar.png', -- optional creator UV guide, relative to the pack
   },
   ```

   `liveryIndex` is the zero-based index in the chosen livery channel. `textureTxn` is the livery texture's name inside the source texture dictionary. Leave `NativeLiveries.resources = {}` to discover started packs that declare vehicle metadata, or set it to a list of resource names to limit the scan.

4. Restart `gs-vehicledesigner`. Stand next to a spawned, networked vehicle of the matching model, select that model in the studio, and click **Check compatibility**. A successful check enables printing for that model. Test-fit a design to verify how it looks on the vehicle.

Reserve only slots dedicated to the Designer. A replacement affects every vehicle using that dictionary and texture, so keep default liveries and textures shared with other models out of the reservation. You can add more dedicated slots, but keep the order and mapping of slots already used for printed designs. If the model has no compatible spare slot, ask its creator to provide a dedicated slot or editable source files for conversion.

Use **UV Layout** with the creator's matching UV guide. A 3D preview requires a matching editable model supplied through the optional `previewModel` setting.

For a missing model or a failed compatibility check, see [Escrowed vehicle troubleshooting](troubleshooting.md#an-escrowed-vehicle-is-missing-or-cannot-print).

---

## Troubleshooting Templates

If a vehicle does not appear in the studio, see [Troubleshooting](troubleshooting.md#vehicles-and-the-pool).
