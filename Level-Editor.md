> Last updated: 2026-04-04

# Overview

<img src="https://github.com/CheMiguel23/SMB3-Bank12/blob/bcdb7bea7c064f676dfee6555c6fbddc48d1f188/b12-wiki/Level%20Editor/level-editor.png" width="800" alt="Level Editor"/>

The Level Editor is the main workspace for building and editing SMB3 rooms. It consists of:

1. `Level Tree` - Allows you to see all levels in the project and open them.
2. `Canvas Toolbar` - Canvas settings and preferences.
3. `Canvas` - A main working space and representation of the currently selected level.
4. `Palette` - Allows you to select entries to place on the canvas.
5. `Right Panel` - Contains 4 tabs: level-wide settings `Header`, selected-entry `Inspector`, room links / `Junctions`, and list of placed `Entries`.

> 💡 **Tip:** Use Alt+1 for quick access!

## Level Tree

<img src="https://github.com/CheMiguel23/SMB3-Bank12/blob/bcdb7bea7c064f676dfee6555c6fbddc48d1f188/b12-wiki/Level%20Editor/level-tree.png" width="180" align="right" alt="Level Tree"/>

Level Tree is a list of all rooms available in the project, including:

- `World-slot levels` - Normal rows tied to a world `normal nodes` and slot index, e.g. `W1_03`.
- `Alt rooms` - Linked child rooms in the same family, e.g. `W1_03 [d1]`.
- `Common Levels` - Shared rooms used by the game in many places, such as Generic Exit rooms, Big `[?] Block` bonus rooms, Coin Ship rooms, White Toad House rooms, Warp Whistle House rooms, and airship room families.
- `Unassigned Levels` Project-owned rooms not bound to a world slot and therefore don't take any bank memory, meaning you can store as many as you want and swap levels freely! See the [Memory Management](Memory-Management) page for more info.

- `Alt rooms` — Linked child rooms in the same family, e.g. `W1_03 [d1]`.
- `Common Levels` — Shared rooms used by the game in many places...
- `Unassigned Levels` — Project-owned rooms not bound to a world slot...

### Columns

The tree consists of 3 columns:

1. `Level Name` - Name for display purposes. Internally, rooms are handled by their ID.
1. `Tileset` - The level's rendering tileset. This column can be hidden in Settings.
1. `Screens` - The number of screens the level consists of. This column can be hidden in Settings.

Alt levels (or sub-levels) are displayed directly under their parent room.

## Canvas Toolbar

Canvas toolbar is located on top of the `Canvas` window and allows to...

<img src="https://github.com/CheMiguel23/SMB3-Bank12/blob/7beef1ca5b699879bab7491d4893888637a77673/b12-wiki/Level%20Editor/canvas-toolbar.png" width="800" alt="Canvas Toolbar"/>

Available controls from left to right:
- `Undo` (Ctrl+Z) - undo last action (up to 500), individual history for each opened level
- `Redo` (Ctrl+Y / Ctrl+Shift+Z) - redo last action
- <picture> <source media="(prefers-color-scheme: dark)" srcset="https://github.com/CheMiguel23/SMB3-Bank12/blob/a90050918824d8e8f1368f2d5537f702ef6e0e00/b12-wiki/svg/delete_sweep_24dp_white.svg"/>
  <img src="https://github.com/CheMiguel23/SMB3-Bank12/blob/a90050918824d8e8f1368f2d5537f702ef6e0e00/b12-wiki/svg/delete_sweep_24dp_black.svg" width="20"/> </picture> `Clear` - Clears the level - removes all tiles and objects (undoable)
