# Stadium Designer

Open `/bbdesigner` as an administrator or with a court permit. Permit holders can start a court in an allowed area. Existing courts can be selected and edited when the player has access.

1. Select the court and set the size, orientation, surface and hoop positions.
2. Use the thumbnail catalog to identify props and arena fittings. Place scoreboards, banners, lights and crowd positions where needed.
3. Save the layout and test it with a player at both rims. Check boundaries, shots, scoreboards and spawn positions.
4. Use the designer’s layout import and export when sharing a setup with another server.

`Config.Designer` controls permits, placement radius, prop limits, public and private courts, and access checks. Private courts use routing buckets beginning at `Config.Designer.bucketBase`, which defaults to **7100**. Keep that range compatible with your server’s other instances. Review allowed props in `config/stadium.lua` and base-map court geometry in `config/courts.lua`.
