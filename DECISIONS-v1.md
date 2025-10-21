# Decisions — v1

- **Connectors**: LeaderLine (`path: "fluid"`), per-node solid/dashed + matching node border.
- **Toggle UI**: circular tap target at the line/box join; shows the *opposite* style (affordance).
- **Delete UI**: pill on the opposite side of the box; two-step (arm → delete) to prevent accidents.
- **Background**: grey rays every 30°, behind connectors; length = `max(800px, 30vh)`.
- **Drawer**: nested scroll with iOS-style tiles; SVG logomarks via GitHub (marks) with logotype fallback.
- **Per-page persistence**: node positions/toggles and tiles saved per diagram in `localStorage`.
- **Reset buttons**: 
  - Reset Nodes → resets only current page nodes to defaults.
  - Reset All Tiles → clears only current page tiles.
- **NetSuite box**: optional at 12 o’clock; black card, white logo; border solid=black, dashed=white.
- **Export JSON**: `"CeligoDiagram/v1"` with `pageId`, `pageTitle`, `canvas`, `nodes[]`, `tiles[]`.
