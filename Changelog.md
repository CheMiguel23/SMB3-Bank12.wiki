> Last updated: 2026-04-04

## v0.1.2
- Level Editor
  - Fixed Hills/TS3-TS14 preview parity so several ceiling slope and corner generators that were showing as transparent in the editor now render the same raw metatiles the ROM uses in-game

-----

## v0.1.1 (consumed by v0.1.2)

- Level Editor
  - The level tree context menu now includes Rename, Unassign, and Delete.
    - Unassign is available for world-map root levels and removes the selected world-map assignment without deleting the level. The level then appears under Unassigned Levels.
    - Delete is available for world-map and unassigned levels, including alt levels.
    - Deleting a level shows a confirmation prompt and permanently removes that level file from the project.
    - If the deleted level is part of an alt chain, the remaining chain is repaired automatically.
    - If a main assigned level is deleted and it has an alt, the first alt is promoted into its place.
    - Any world-map and object-source references to the deleted level are cleared automatically to avoid broken references.
  - Enabled selection box for vars/fixed when "Overlay" toggle is off
  - Level editor canvas context menus now show shortcut hints for Cut, Copy, Paste, Duplicate, and Delete, and those hints stay in sync with custom keybindings.
  - Fixed horizontal and vertical resizing for scaled-width/height generators so dragging now snaps correctly to each generator's actual multi-tile width.
  - Prefab placement previews now render object members at their proper sprite size and offset instead of squishing them into a single tile.
  - Level Header spawn dropdowns now show real in-game row/column meanings and are ordered by actual screen position.
  - Junctions now warn when a destination screen points past the linked alt level’s screen count, without clamping or changing the raw stored value.
  - Level editor selection, multi-select, and resize flows now update the inspector through one canvas-owned path, reducing duplicate logic and keeping inspector state consistent without changing undo behavior.
- Main application
  - Opening or creating a project from the hub now fully resets the current editor session first, so it behaves like a fresh app start into the new project. This clears open tabs and project-scoped UI state, flushes pending saves from the previous project, and prevents stale level/world map state from leaking across project switches.

---

## v0.1.0 (2026-04-03)

- Initial release