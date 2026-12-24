# Example: The Salt Flats (a run of its own)

A run of its own: the party lands on the bed of a sea that is gone, gathers salt off what it kills, trades some of it,
and pays the rest at an altar to call the Salt Idol. Breaking it wins.

| What it shows | Where |
| --- | --- |
| A planet built of the mod's own pieces, with its air, sky, ground, creatures and weather | `api.planet` |
| A currency, paid for kills and spent on map objects | `api.currency`, `enemy.killed` |
| A trader made of data alone, and an altar that does something of the mod's | `api.map_object`, `on_use` |
| A price the whole party pays together | `object.pay` |
| A mini-boss with two phases of attacks, its own model and clips and a face | `api.enemy`, `api.enemy_attack`, `api.item` |
| A look put on it in its second phase, and weather called over the level | `boss.phase`, `world.set_look`, `world.set_weather` |
| A weather of its own | `api.weather` |
| Music of its own, two layers, the second when much is going on | `api.music`, `music.update` |
| A goal on the screen and a win of its own | `world.objectives`, `world.finish_run` |

The altar and the trader stand near where you land. Interact (`E`) uses them.

One of the example mods of the game Direction Down: play it, take it apart, start your own from it.

## Play it

In the game's client (**Mods**, **My mods**) or in the game's mods menu, install `vblacksquare/direction-down-example-saltflat`.

## Change it

The installed game runs the mod straight from this folder (on macOS the program is inside the `.app`):

```bash
<game> -- --mod-dev="$PWD"
```

`reload` in the console takes a change in. `--check-mod="$PWD"` says what is wrong with the mod, `--pack-mod="$PWD"` makes
`build/example_saltflat.pck`. The mod API is described in `docs/modding.md` and `docs/modding-tutorial.md`, which come with the game.
For a mod of your own change `id`, `name`, `author` and `repo` in `mod.json`, and the folder's texts in `lang/`.

A tag `v` and the `version` of `mod.json` releases the mod: the workflow packs it and attaches the pack.

## Where it comes from

The original is part of the game's sources, whose tests run it. This repository is a copy that follows it.
