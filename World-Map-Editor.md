# Overview

> Last updated: 2026-04-05

# Overview

<img width="800" alt="World Map Editor" src="https://github.com/user-attachments/assets/30679092-d3cd-44d4-8562-ca2249d32ac5" />

The World Map Editor is the main workspace for building and editing SMB3 world maps.

It consists of:
1. [`World Map Tree`](#world-map-tree) - Lists all 9 worlds available in the project.
2. [`Canvas Toolbar`](#canvas-toolbar) - Canvas settings and painting controls.
3. [`World Map Canvas`](#world-map-canvas) - The main working area for painting tiles and placing nodes.
4. [`Palette`](#palette) - Allows you to select tiles for placement.
5. [`Right Panel`](#right-panel) - Contains 4 tabs: tile information [`Inspector`](#inspector), world-wide settings and Boom Boom effects [`Properties`](#properties), object placement and airship routes [`Map Objects`](#map-objects), and list of placed nodes [`Entries`](#entries).

> ℹ️ The World Map Editor works with three distinct element types:
> - `Tiles` - Decorative map graphics painted onto the canvas. Most are purely visual, though some carry minor logic.
> - `Nodes` - Placed on top of tiles, nodes define map logic: which level loads, special locations such as Toad Houses and mini-games. Node types are organized for editor convenience and do not necessarily reflect the underlying ROM structure directly.
> - `Map Objects` - Rendered as they appear in-game. Includes interactive elements such as Bros and airships, managed separately from tiles and nodes.

## World Map Tree

A list of all 9 worlds. A filter field is available at the top, though with only 9 entries it is rarely needed. The tree has no context menu.

> ℹ️ World 9 is not editable YET and it is encoded directly from the vanilla ROM and stored as-is in the project.

Worlds and levels share the same workspace - all opened tabs appear together in the canvas. Switching to a world tab activates the World Map Editor; switching to a level tab activates the Level Editor.

## Canvas Toolbar

Canvas Toolbar provides controls for undo/redo, toggling visual aids, and adding/removing screens as well as zoom controls.

<img width="800" alt="WM Canvas Toolbar" src="https://github.com/user-attachments/assets/ec3577f3-7470-4ba1-9f98-9607cddd8889" />


Available controls from left to right:

- ![Undo](https://github.com/user-attachments/assets/21e3bcf8-572a-401e-a169-435cb9ad5cfd) `Undo` (Ctrl+Z) - Undo last action.
- ![Redo](https://github.com/user-attachments/assets/1ed21951-fff3-4765-b7f6-03a683bc6750) `Redo` (Ctrl+Y / Ctrl+Shift+Z) - Redo last action.
- ![Animation](https://github.com/user-attachments/assets/2c3c05d8-2ce3-43cb-84b3-d9a02bdeee28) `Animation` - Toggles tile animations as they appear in-game.
- ![Grid Lines](https://github.com/user-attachments/assets/921c40e8-9d3e-4422-9128-259ccd83f65e)![Grid Lines Off](https://github.com/user-attachments/assets/100c3b1e-9b4e-41a6-8d4f-64711c28b59a) `Grid Lines` - Toggles grid lines on/off. Color and width can be configured in `Settings > Canvases`.
- ![Screen Boundaries](https://github.com/user-attachments/assets/a9a2709f-c00d-40dc-8bc1-cc31d22bd1c9) `Screen Boundaries` - Toggles screen boundary lines and screen numbers on/off. Color and width can be configured in `Settings > Canvases`.
- ![Overlays](https://github.com/user-attachments/assets/cfd10048-afae-4f37-8da3-07acbd5f56ef) `Overlays` - Toggles node markers and object rendering on/off. Useful when focusing on tile painting.
- ![Remove Screen](https://github.com/user-attachments/assets/e5b522af-3d2a-46d0-b436-9f93aab07e18)![Add Screen](https://github.com/user-attachments/assets/d9c5b350-ebbb-43fd-9b9f-5f4d1d71302f) `Remove/Add Screen` - Removes the last screen or adds an empty screen. The number of screens is shown between the two buttons.
- `Zoom` - Allows you to control the zoom level, including by entering a value manually.

> ℹ️ A world map can have a maximum of **4 screens**.

## World Map Canvas

The main working area for painting tiles and placing nodes and objects.

<img width="800" alt="World Map Canvas" src="placeholder"/>

**Painting tiles:**
- Single click places one tile and deselects it.
- Hold Shift and click to place multiple instances of the selected tile.
- Click and drag to paint continuously across the canvas.

**Moving and deleting:**
- Drag and drop any placed tile, node, or object to reposition it (or use arrow keys).
- Delete via Del key.

> ⚠️ When a tile is moved or deleted, the vacated position is automatically filled with `0x42 Plain Ground`. This fill tile can be changed in `Properties > Fill Tile` by enabling the checkbox and selecting any tile ID.

**Navigation:**
- `Pan` using the middle mouse button, scrollbars, or the mouse wheel.
  - Default: scrolls horizontally. Hold Shift + mouse wheel to scroll vertically. Direction can be configured in `Settings`.
- `Zoom` using Ctrl+mouse wheel. Scroll direction can be configured in `Settings`.

> ℹ️ There is no right-click context menu or multi-select on the World Map Canvas. Nodes are added via the [`Entries`](#entries) panel and placed at coordinates 0,0 by default. Objects are managed via the [`Map Objects`](#map-objects) panel and are not placed freely - see those sections for details.

## World Map Palette

<img width="800" alt="World Map Palette" src="placeholder"/>

The Palette provides access to all placeable map tiles, organized into 3 tabs:
- `All` - All available tiles, organized into 4 sections mirroring the ROM's sub-palette encoding. There are no strict rules for which section belongs to 
  which world - the vanilla game mixes them freely as well.
- `Recent` - Your last 20 tile picks.
- `Fav` - Saved favorites.

A filter field above the tabs allows searching tiles by name or ID. Not all tiles are named yet.

> ℹ️ The Palette contains tiles only. Nodes and objects are added and managed through their respective panels - [`Entries`](#entries) and [`Map Objects`](#map-objects).

## Right Panel

Right panel consists of:
- [`Inspector`](#inspector) - Shows information about the selected element on the canvas.
- [`Properties`](#properties) - World-wide settings and Boom Boom effects.
- [`Map Objects`](#map-objects) - Object placement and airship route settings.
- [`Entries`](#entries) - List of all placed nodes.

### Inspector

Behavior depends on what is currently selected on the canvas:

- **Tile selected** (yellow border) - shows the tile name only.
- **Node selected** (green, orange or grey border) - shows full node fields, described below.
- **Object selected** (purple border) - the `Map Objects` panel opens instead automatically.

---

#### Normal Node

Defines an enterable level or a Hammer Bro encounter, depending on the underlying tile or object.

- If placed on an **enterable tile** - the node loads a level when the player enters it.
- If placed on a **non-enterable tile** - the node defines the level used for a Hammer Bro encounter.

> ℹ️ Enterable tiles are those from the first quadrant of the Palette (0-quadrant), starting from `0x03 Level Panel 1`. These tiles also have a **flip effect** when the level is completed - the flipped tile can be previewed in the **Tile Events** window (`Tile Events...` button below the World Tree) > M/L Overlay Tiles section. This flip is not yet editable in the editor.

**Inspector fields (top to bottom):**

- `Type` - Node type.
- `Screen` - Screen where the node is located.
- `Y` - Tile row.
- `X` - Tile column.
- `Tileset` - Always disabled - derived automatically from the assigned level. The editor keeps this in sync with the level's actual tileset.
- `Layout` - The level assigned to this node. Dropdown lists all levels including unassigned.
- `Object Ptr` - Pointer in the object bank used for this level's objects.
- `Sync` - When checked, `Object Ptr` is automatically synced to match the assigned `Layout` and cannot be edited manually.

**Layout assignment:**

Clicking the `Layout` dropdown shows all levels in the project, including unassigned ones. When a level is reassigned to a different node:
- The newly assigned level (and its alt family) moves to the corresponding world branch in the World Tree.
- If the swapped-out level is not assigned to any other node, it is moved to Unassigned Levels along with its alt family.

Multiple nodes can share the same Layout - this is common in the vanilla game for Hammer Bro encounters that reuse the same single-screen level. During ROM building, identical levels are encoded only once (verified by hash), so shared layouts save memory rather than duplicating data.

**Layout and Object Ptr:**

Levels and their objects are stored in separate memory banks. `Object Ptr` explicitly points to the memory location of the object data for this level. Like layouts, object pointers are frequently reused across nodes in the vanilla game.

In practice, if a level was designed with specific objects in mind, the user can select the matching level by name from the `Object Ptr` dropdown - or simply check `Sync` to have the editor keep them in sync automatically.



----

<details>
<summary>Changelog</summary>

```
2026-04-05 Initial commit
```

</details>