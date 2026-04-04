> Last updated: 2026-04-04

# Overview

<img width="800" alt="Level Editor" src="https://github.com/user-attachments/assets/8a59610b-0d90-4841-b8df-8b029cb3824f" />

The Level Editor is the main workspace for building and editing SMB3 rooms. It consists of:

1. `Level Tree` - Allows you to see all levels in the project and open them.
2. `Canvas Toolbar` - Canvas settings and preferences.
3. `Canvas` - A main working space and representation of the currently selected level.
4. `Palette` - Allows you to select entries to place on the canvas.
5. `Right Panel` - Contains 4 tabs: level-wide settings `Header`, selected-entry `Inspector`, room links / `Junctions`, and list of placed `Entries`.

> 💡 **Tip:** Use Alt+1 for quick access!

## Level Tree

<img width="200" align="right" alt="Level Tree" src="https://github.com/user-attachments/assets/da27da09-b3d3-44a3-9eff-dc25e5c13c9b" />

Level Tree is a list of all rooms available in the project, including:

- `World-slot levels` - Normal rows tied to a world `normal nodes` and slot index, e.g. `W1_03`.
- `Alt rooms` - Linked child rooms in the same family, e.g. `W1_03 [d1]`.
- `Common Levels` - Shared rooms used by the game in many places, such as Generic Exit rooms, Big `[?] Block` bonus rooms, Coin Ship rooms, White Toad House rooms, Warp Whistle House rooms, and airship room families.
- `Unassigned Levels` - Project-owned rooms not bound to a world slot and therefore don't take any bank memory, meaning you can store as many as you want and swap levels freely! See the [Memory Management](Memory-Management) page for more info.

Level Tree context menu includes:
- `Rename` - change the visible name of the room
- `Unassign` - available for world-map root levels and removes the selected world-map assignment without deleting the level. The level then appears under Unassigned Levels.
- `Delete` - available for world-map and unassigned levels, including alt levels.
  - Deleting a level shows a confirmation prompt and **permanently** removes that level file from the project.
  - If the deleted level is part of an alt chain, the remaining chain is repaired automatically.
  - If a main assigned level is deleted and it has an alt, the first alt is promoted into its place.
  - Any world-map and object-source references to the deleted level are cleared automatically to avoid broken references.

### Columns

The tree consists of 3 columns:

1. `Level Name` - Name for display purposes. Internally, rooms are handled by their ID.
1. `Tileset` - The level's rendering tileset. This column can be hidden in Settings.
1. `Screens` - The number of screens the level consists of. This column can be hidden in Settings.

Alt levels (or sub-levels) are displayed directly under their parent room.

## Canvas Toolbar

Canvas Toolbar is located on top of the `Canvas` window and provides controls for undo/redo, level clearing, toggling visual aids, and adding/removing screens as well as zoom controls.

<img width="800" alt="Canvas Toolbar" src="https://github.com/user-attachments/assets/83a8d919-f4ec-4e6e-a1ca-f1e31b9d2148"/>

Available controls from left to right:

<table align="right"><tr><td align="center">
<img width="350" alt="Anim+P-Switch" src="https://github.com/user-attachments/assets/c7df7b49-a49a-4411-bf13-78937d797c13"/>
<br/><sub>Animation and P-Switch toggles</sub>
</td></tr></table>

- ![Undo](https://github.com/user-attachments/assets/21e3bcf8-572a-401e-a169-435cb9ad5cfd) `Undo` (Ctrl+Z) - Undo last action (up to 500), individual history for each opened level.
- ![Redo](https://github.com/user-attachments/assets/1ed21951-fff3-4765-b7f6-03a683bc6750) `Redo` (Ctrl+Y / Ctrl+Shift+Z) - Redo last action.
- ![Clear](https://github.com/user-attachments/assets/c73f4978-495e-44e0-99c1-783e7b6bd478) `Clear` - Clears the level, removing all tiles and objects (undoable).
- ![Tiles](https://github.com/user-attachments/assets/9a7c2c5c-ea4b-481c-882b-85be5b216702) `Tiles` (Ctrl+T) - Display all `metatiles` available for the selected `Level Tileset`.
- ![P-Switch](https://github.com/user-attachments/assets/29034305-ff61-4c57-bf89-a1a285ba6a8d) `P-Switch` - Mimics the game P-Switch.
- ![Animation](https://github.com/user-attachments/assets/2c3c05d8-2ce3-43cb-84b3-d9a02bdeee28) `Animation` - Toggles tile animations as they appear in-game.
- ![Grid Lines](https://github.com/user-attachments/assets/921c40e8-9d3e-4422-9128-259ccd83f65e)![Grid Lines Off](https://github.com/user-attachments/assets/100c3b1e-9b4e-41a6-8d4f-64711c28b59a) `Grid Lines` - Toggles grid lines and row numbers on/off. Color and width can be configured in `Settings > Canvases`.
- ![Screen Boundaries](https://github.com/user-attachments/assets/a9a2709f-c00d-40dc-8bc1-cc31d22bd1c9) `Screen Boundaries` - Toggles screen boundary lines (every 16 columns) and screen numbers on/off. Color and width can be configured in `Settings > Canvases`.
- ![Overlays](https://github.com/user-attachments/assets/cfd10048-afae-4f37-8da3-07acbd5f56ef) `Overlays` - Toggles semi-transparent overlays and tile indicators on/off. Colors can be configured in `Settings > Canvases`.
- ![Viewport](https://github.com/user-attachments/assets/58346c68-3982-488e-8feb-da6bb5c480c8) `Viewport` - Shows visible vertical area (WIP)
- ![Remove Screen](https://github.com/user-attachments/assets/e5b522af-3d2a-46d0-b436-9f93aab07e18)![Add Screen](https://github.com/user-attachments/assets/d9c5b350-ebbb-43fd-9b9f-5f4d1d71302f) - `Remove/Add Screen` - Removes the last screen or adds an empty screen to the end of the level. The number of screens is shown between the two buttons.
- `Zoom` - Allows you to control the zoom level, including by entering a value manually.

> ⚠️ **Important:** Some `objects`, e.g. all types of `Cannon fire`, are not rendered and are represented as a solid red tile. Turning `Overlays` off will hide them completely from the canvas.