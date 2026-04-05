> Last updated: 2026-04-05

# Overview

<img width="800" alt="Graphics Editor" src="placeholder"/>

The Graphics Editor is the main workspace for editing the visual assets of the project. It operates in three modes, switched via the three buttons at the top of the center panel:

- [`Metatiles`](#metatiles) - Edit metatile pixel art and tile composition.
- [`Objects`](#objects) - Edit individual tiles that form in-game objects and characters.
- [`Tiles`](#tiles) - Edit raw tile banks directly.

**Shared across all modes:**

- A **tree** on the left for navigating available assets. Structure varies by mode.
- A **Preview panel** at the bottom - select any level from the dropdown to render it live. All edits are reflected immediately. Supports zoom and pan. The selected level persists when switching between modes and editors.

> ℹ️ Transparent pixels are shown as a checkerboard in tile and metatile views, and as grey in color swatches.

> 💡 **Color picker:** Alt+Click any pixel to sample its color as the active drawing color.


## Metatiles

<img width="800" alt="Metatiles mode" src="placeholder"/>

Edit the pixel art and tile composition of metatiles. A metatile is a 2×2 arrangement of 4 tiles used as the base building block for level layouts.

---

### Tree

The left panel lists all generators derived from the selected tileset and BG bank. Entries are split into two collapsible groups: `Var` and `Fixed`. A filter field is available at the top.

---

### Settings

At the top of the right panel, two dropdowns define the source:

- `Tileset` - The rendering tileset.
- `BG Bank` - The background tile bank.

> 💡 Enable **From Level** to replace both dropdowns with a single level selector. The editor automatically derives the tileset and BG bank from the selected level's Header settings.

---

### Center Panel

Displays all metatiles available for the selected tileset and BG bank combination. Supports zoom and pan.

When a generator is selected in the tree, its corresponding metatile is highlighted with a yellow border in this view.
---

### Editing a Metatile

Selecting a metatile in the tree opens its details in the right panel:

- `Index` - Hex index of the metatile.
- `Palette` - Sub-palette used by this metatile (0–3). Each sub-palette provides 4 colors. The available sub-palettes are determined by the BG bank. Which sub-palette applies to a metatile is determined by its position within the metatile set - the set is divided into 4 sections, each using one of the 4 sub-palettes.

Below the index and palette, an **enlarged metatile view** shows the 2×2 tile composition with light divider lines between quadrants. Transparent pixels are shown as a checkerboard.

**Drawing:**

Four color swatches are shown below the enlarged view, corresponding to the metatile's sub-palette. Click any color to select it, then draw on the enlarged metatile using the pixel pencil. The first color is always transparent (shown as grey in the swatch).

All changes are immediately reflected in the enlarged view and in the center panel.

> ⚠️ If any of the 4 tiles forming the metatile is shared with another metatile, a warning is displayed below the metatile. Drawing on a shared tile will affect all metatiles that use it. Shared tiles are not yet highlighted visually - this will be added in a future version.

**Replacing a tile:**

Click any of the 4 tiles in the **dissected view** to open a tile picker. The picker shows all available tiles in greyscale. Clicking any tile immediately replaces the selected quadrant. The picker closes when clicking anywhere outside it.

---

### Dissected View

Below the enlarged metatile, the right panel shows the 4 individual tiles that form the metatile in greyscale, labeled by position:

| Label | Position |
|---|---|
| `UL` | Upper Left |
| `UR` | Upper Right |
| `LL` | Lower Left |
| `LR` | Lower Right |

Each quadrant displays the tile graphic and its hex index. Click any quadrant to open the tile picker and replace that tile.

----

<details>
<summary>Changelog</summary>

```
2026-04-05 Initial commit
```

</details>