# Minecaft

A browser-based, single-player 3D voxel survival sandbox built with Three.js. It uses original code and simple procedural block materials rather than Minecraft's proprietary source code or assets.

## Run

Enable GitHub Pages for the `main` branch and `/ (root)` in repository Settings → Pages, then open the published Pages URL. The game imports Three.js from jsDelivr, so an internet connection is required.

## Controls

- **WASD** move; **mouse** look
- **Space** jump; **Shift** sprint
- **Left click** mine blocks / attack nearby creatures
- **Right click** place blocks / use stations / toggle lamps
- **1–9** or mouse wheel selects a hotbar slot
- **E** inventory; **C** crafting; **F** eat food; **N** cycle dimensions; **Esc** pause

## Current systems

- Procedurally generated finite terrain with biome-like regions, trees, ore pockets, cave-like gaps, village-style buildings and farm plots
- First-person movement with basic collision checks, mining, block placement, hotbar, inventory, and browser-local saves
- 16×16 chunk-organized render groups (the world is still finite, not infinite streamed terrain)
- Crafting for building blocks, tools, weapons, armor, utility blocks, and materials
- Furnace-style smelting that consumes coal as fuel
- Farming with planted seeds, multiple crop growth stages, and harvesting
- Basic falling/spreading water and lava
- Redstone ore/dust and manually toggleable lamps
- Overworld, Nether-like, and End-like experimental dimensions, with the active dimension saved
- Several creature types, simple day/night behavior, drops, health, hunger, food, experience, levels, and respawning
- Basic tool durability and armor-based damage reduction

## Prototype limitations

This remains an expanding original voxel-game prototype, not a complete one-to-one Minecraft recreation. Terrain is finite; chunk groups are for rendering organization, not infinite world streaming. Fluids, villages, creature AI, dimensions, redstone, equipment, and enchanting are simplified foundations. Enchanting currently improves tracked durability rather than providing a full enchantment system. There is no multiplayer yet.