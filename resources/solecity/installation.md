# Installation

1. Install the resource as **gs-solecity** in your server's resources directory. Keep the complete folder, including `stream/`, `web/dui/`, the texture-parenting metadata and the timecycle file.
2. Add `ensure gs-solecity` to `server.cfg`.
3. Restart the server and reconnect. Visit the entrance at **vector3(-19.45, -107.61, 56.10)** using your existing admin tools.

The animated displays run from the bundled pages. Installation requires no framework, SQL import or additional UI build.

## Source Edition

Install the source package as `gs-solecity` and restart the server. If replacing an existing copy, back up your door and display settings first and merge them into the source package. Keep the map's resource name, especially when it shares the block with SWIRLZ. The bundled `LICENSE.txt` lists the personal-use terms.

## With SWIRLZ

Keep the neighboring map in its original **10store-swirlz** folder. Ensure it before Sole City.

```cfg
ensure 10store-swirlz
ensure gs-solecity
```

Sole City selects the matching lot collision at runtime. The two maps stream overlapping block collision files, so keep the neighboring folder name sorting before `gs-solecity`. If you used `zz_solecity_swirlz` or `solecity-swirlz` with a development copy, remove the helper's `ensure` entry when using the standard folder names.

## First run

- Walk through the double sliding entrance, the sales floor and the office door.
- Check the pavement and rear alley for old props, invisible collision or missing ground. If you run the neighboring map, check its courtyard as well.
- Check the three interior posters and the two faces of the blade sign as you approach and after leaving and returning.
- Verify the hall and office lighting and portal visibility from indoors and outdoors.
