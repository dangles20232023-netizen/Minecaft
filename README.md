# Minecaft

A browser-based, single-player 3D voxel survival sandbox built with Three.js. It uses original code and simple procedural block materials rather than Minecraft's proprietary source code or assets.

## Run

Enable GitHub Pages for the `main` branch and `/ (root)` in repository Settings → Pages, then open the published Pages URL. The game imports Three.js from jsDelivr, so an internet connection is required.

## Controls

- **WASD** move; **mouse** look
- **Space** jump; **Shift** sprint
- **Left click** mine blocks / attack nearby creatures
- **Right click** place the selected block
- **1–9** or mouse wheel selects a hotbar slot
- **E** inventory; **C** crafting; **Esc** pause

## Current systems

- Procedural terrain with several surface regions, trees, underground ore pockets, and cave-like openings
- First-person movement, jumping, mining, block placement, hotbar, and inventory
- Crafting recipes for planks, sticks, tools, a crafting table, furnace, torches, and glass
- Health, hunger, day/night lighting, simple hostile creature behavior, and respawning
- Browser-local world saves using localStorage

This is an evolving prototype. It is not a complete one-to-one recreation of Minecraft; advanced systems such as full fluid simulation, redstone, villages, the Nether/End, broad mob variety, and multiplayer are not implemented yet.