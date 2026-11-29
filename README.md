# Atlantic Trade Route Assets

A MakeCode Arcade asset pack containing the original pixel-art images extracted from the Atlantic Trade Route game. The PNG source files preserve the sprites as they are drawn in `main.ts` in the original game repository.

## Included images

- `ship` and `pirateShip`
- `sailor` and `trader`
- `unionJackPort`
- `dock`
- `colony`
- `fort` and `fortVariant2`
- `cargo`
- `palmTree`
- `storehouse`
- `marketStall`
- `cratesAndBarrel`

## Regenerate the MakeCode resources

The `sprites/` directory contains the original-size RGBA PNGs and the `meta.json` configuration used by PXT. From the package root, run:

```sh
pxt buildsprites sprites
```

This regenerates `images.g.jres` and `images.g.ts`. Both generated files are registered in `pxt.json`. The project palette is the standard 16-color MakeCode Arcade palette, and the JRes namespace is `images.atlantic_trade_route_assets` so the fixed instances are available in the image picker.

The project is marked as an asset pack; it contains no game logic.
