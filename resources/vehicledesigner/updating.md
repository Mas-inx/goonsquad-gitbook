# Updating to 1.0.2

- Large images and design data are sent in acknowledged chunks during upload and download.
- Index **0** is reserved for plain paint on generated models. The 16 live slots use native indices **1–16**. Existing saved designs and printed versions retain their database IDs.
- Preview and conversion now account for linked tuning assemblies on supported models. Fit the corresponding tuning option in game to see its finish.
- Rebuilds preserve existing deployed output when a deployed model fails conversion. A new vehicle with no convertible paint geometry can be skipped so the other models can deploy.

## Replace the resource

1. Back up the database and your current `gs-vehicledesigner` folder. Keep your vehicle template inputs, native preview assets, and any separately generated export packs.
2. Install the complete `1.0.2` resource using the same folder name. Merge server settings, credentials and customized adapters into the new files. Keep the original database and its installed-livery records.
3. Restore your local `vehicle_templates/` and `native_assets/`, if used. Retain your current generated `stream/`, `data/` and `uv_output/` alongside the templates so a failed rebuild has previous output to preserve.
4. Restart the server and let the automatic pool pass finish. Follow the console prompt to restart again if it rebuilt vehicle assets.
5. With two clients, test a large saved design and printed item, an existing installed finish, and a plain vehicle parked beside a finished vehicle of the same model. If you use a model with a linked tuning assembly, test the intended tuning option on it too.

If you use the optional private AI companion, deploy its matching build with this release so it uses the same chunked request transport. See [Troubleshooting](troubleshooting.md) and [Adding Vehicles](vehicles.md).
