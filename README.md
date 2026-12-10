# Minecaft

A browser-based, single-player 3D voxel survival sandbox built with Three.js. It uses original code and simple procedural block materials rather than Minecraft's proprietary source code or assets.

## Run

Enable GitHub Pages for the `main` branch and `/ (root)` in repository Settings → Pages, then open the published Pages URL. The game imports Three.js from jsDelivr, so an internet connection is required.

## Controls

- **WASD** move; **mouse** look
- **Space** jump; **Shift** sprint
- **Left click** mine blocks / attack nearby creatures
- **Right click** place blocks / use some stations
- **1–9** or mouse wheel selects a hotbar slot
- **E** inventory; **C** crafting; **F** eat food; **N** cycle dimensions; **Esc** pause

## Current systems

- Procedurally generated finite terrain with biome-like regions, trees, ore pockets, cave-like gaps, scattered village-style buildings and farm plots
- First-person movement, mining, block placement, hotbar, inventory, and browser-local save/load
- Chunk-organized terrain rendering (16×16 render groups; the world itself is still finite rather than infinite)
- Crafting recipes for basic building blocks, tools, weapons, utility blocks, and materials
- Furnace-style quick smelting for ores, sand, and food
- Basic farming loop with seeds, farmland, crop growth, and harvesting
- Water and lava blocks with simple prototype spreading/falling behavior
- Redstone dust and lamp items, plus basic mob drops and experience/level tracking
- Overworld, Nether-like, and End-like experimental dimensions (press **N** to cycle)
- Several creature types, day/night behavior, health, hunger, food, and respawning

## Prototype limitations

This is an expanding original voxel-game prototype, not a complete one-to-one Minecraft recreation. Terrain is finite; chunk groups are for rendering organization, not infinite world streaming. Fluid behavior, farming, villages, crafting, smelting, creature AI, dimensions, redstone, armor, and enchanting are simplified foundations and do not yet reproduce the depth or behavior of the full Minecraft systems. There is no multiplayer yet.