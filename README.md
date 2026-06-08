# One Block Sprinter

A small custom [Origins](https://modrinth.com/mod/origins) datapack adding one origin:

## One Block Sprinter

- **1 block tall** using Pehkui scaling
- **Runs fast** via a movement-speed attribute boost
- Uses the standard Origins `origin` layer, so it appears in the normal origin selection screen

## Requirements

- Minecraft Java Edition with Origins installed
- Pehkui installed — required for the 1-block-tall scaling
- A Minecraft version whose datapack format is compatible with `pack_format: 15` by default. If your server/client uses another Minecraft version, update `pack.mcmeta` accordingly.

## Install

1. Download this repository as a `.zip` or clone it.
2. Put the datapack folder or zip into your world's `datapacks/` folder.
3. Run `/reload` or restart the world/server.
4. Choose **One Block Sprinter** from the Origins selection screen.

## Files of interest

- `data/dylan_origins/origins/one_block_sprinter.json` — origin definition
- `data/dylan_origins/powers/one_block_sprinter/one_block_tall.json` — Pehkui height/width scaling
- `data/dylan_origins/powers/one_block_sprinter/run_fast.json` — speed boost
- `data/origins/origin_layers/origin.json` — adds the origin to the normal Origins layer
