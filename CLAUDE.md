# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is Voltempo's Business Management System (BMS) repository. It currently contains a single embeddable HTML page (`voltempo-process-embed.html`) that renders an interactive ISO Process Map for Voltempo's Integrated Management System (IMS), covering ISO 9001 (Quality), 14001 (Environmental), and 45001 (H&S).

Voltempo designs, manufactures, and deploys EV charging equipment (HyperChargers).

## Architecture

The file is entirely self-contained — no build step, no package manager, no external dependencies beyond a Google Fonts stylesheet.

**Structure of `voltempo-process-embed.html`:**

- **SVG process map** (left panel): An animated radial diagram with 8 clickable clause nodes (Cl.4–Cl.10 + Interested Parties), connected by arc arrows showing process flow and PDCA feedback loops.
- **Clause detail panel** (right panel): Displays the selected clause's tag, name, description, and downstream feeds. Hidden by default; shown when a node is selected.
- **Data object `D`** (inline `<script>`): A JS object keyed by clause number (0, 4–10) containing `tag`, `name`, `desc`, and `feeds` for each ISO clause. This is where content edits go.
- **`sel(id)` function**: The sole JS function — handles node selection, dimming unselected nodes, and populating the detail panel.

**Colour coding of clause nodes:**

| Colour | Clauses |
|--------|---------|
| `#00d4aa` (teal) | Cl.4 Context, Cl.8 Operations |
| `#00a8ff` (blue) | Cl.5 Leadership, Cl.7 Support |
| `#f59e0b` (amber) | Cl.6 Planning, Cl.9 Evaluation |
| `#a855f7` (purple) | Cl.10 Improvement |
| `#5c6f88` (grey, dashed) | Interested Parties (input node) |

**Typography:** Bebas Neue (headings/clause labels), DM Sans (body), DM Mono (tags/codes) — all loaded from Google Fonts.

## Developing

No build or install steps required. Open the HTML file directly in a browser to preview:

```bash
# Quick local preview
open voltempo-process-embed.html        # macOS
xdg-open voltempo-process-embed.html   # Linux
```

To update clause content (descriptions, feeds text), edit the `D` object in the `<script>` block at the bottom of the file. To add a new clause node, add an entry to `D`, add an SVG `<g class="pnode">` element, add a list row `.pr`, and wire up the colour/arrow connections.
