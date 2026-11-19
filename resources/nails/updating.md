# Updating to 1.0.2

Version 1.0.2 adds qb-target support for customer chairs, technician stools, kiosks, duty and management points. Target entries register when the selected provider becomes available and are rebuilt when it restarts.

1. Back up the resource, `gs_nails_designs`, framework character metadata and any server resource KVP used by older ESX builds.
2. Stop GS Nails and replace the runtime files. Keep the resource name `gs_nails`.
3. Merge your settings into the new `config.lua`. Preserve locations, job definitions, metadata keys, media settings and enabled gender packs. Keep the updated `client/bridge.lua` when switching providers.
4. Start the core, database, `ox_lib` and selected target resource before `gs_nails`. Set `Config.Target = 'qb'` for qb-target, `'ox'` for ox_target, or `'auto'` to prefer ox_target when both are running at startup.
5. If you use hosted media, put your existing credentials in the [server convars](integrations.md#hosted-images) before starting the updated resource. Keep backups of externally hosted designs.
6. Check customer and technician targets, duty, management and kiosks. Run a complete appointment including preview, cash or card payment, and reconnect.

Keep the supplied catalog, templates, both apparel metadata files, streamed packs and production UI together. Keep the same framework and metadata key to retain existing design ownership and worn selections.
