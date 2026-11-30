# Atlantic Trade Route Assets

A MakeCode Arcade extension containing the original pixel-art sprites used by the Atlantic Trade Route game. The `sprites/` folder holds the original-size PNG files and `meta.json` configuration; `images.g.ts` and `images.g.jres` are the generated MakeCode resources.

## Included sprites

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

## Use in a MakeCode Arcade project

Add this repository as a dependency. The sprites are available under the `images.atlantic_trade_route_assets` namespace, for example:

```ts
let ship = sprites.create(images.atlantic_trade_route_assets.ship, SpriteKind.Player)
```

## Regenerate the image resources

From the package root, run:

```sh
pxt buildsprites sprites
```

This regenerates `images.g.jres` and `images.g.ts` from the PNG sources and `sprites/meta.json`. Keep both generated files in sync with the source images.

This repository is a regular MakeCode Arcade extension containing image resources only; the game logic remains in the game repository.
