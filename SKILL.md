---
name: gds-layout
description: Generate nanofabrication mask/layout source code and GDS/GDSII files from user-described structures. Use when the user asks for GDS, GDSII, layout, mask design, EBL pattern, Tanner/KLayout-compatible geometry, photonic crystal arrays, hole arrays, metasurfaces, gratings, grid/mesa structures, Python-to-GDS generation, gdsfactory/gdstk scripts, or Chinese 版图 generation from parameters or reference GDS/Python files.
owner: ZenghaoL
status: stable
version: 1.0.0
---

# GDS Layout

## Overview

Create reproducible Python-driven GDS layouts. Convert the user's structure description into a parameterized spec, generate a Python source file, run it when dependencies are available, and verify the resulting `.gds` honestly.

## Workflow

1. Inspect any reference `.py`, `.gds`, screenshots, or process notes before choosing geometry conventions.
2. Clarify units and fabrication intent: nm versus um, positive/negative mask tone, etch/protect layers, top-cell name, array size, pitch, margins, and layer/datatype pairs.
3. Write a small JSON spec in the output folder before generating code. Keep all critical dimensions explicit in microns, even when the user speaks in nm.
4. Use `scripts/generate_grid_mesa_layout.py` for raised mesa/grid structures with periodic internal holes, or write a custom `gdsfactory`/`gdstk` script following `references/layout_patterns.md`.
5. Generate both:
   - an editable Python source file;
   - the corresponding `.gds` file if the required GDS backend is installed.
6. Validate the output: file exists, size is nonzero, top cell and expected cell names are present, and reported dimensions match the spec. If GDS generation cannot run because a backend is missing, return the Python file and state the missing dependency.

## Standard Command

For a grid-mesa-with-holes spec:

```powershell
python .\scripts\generate_grid_mesa_layout.py `
  --spec .\layout_spec.json `
  --out-dir .\layout_out `
  --backend gdstk `
  --run
```

Use `--backend gdsfactory` when matching the user's existing `wangge.py` style exactly. Use `--backend gdstk` for a lighter direct-GDS backend. Without `--run`, the script only writes the generated Python source and manifest.

## Reference Routing

Read `references/layout_patterns.md` when:

- converting natural-language structures into parameters;
- adapting the provided `wangge.py` style;
- choosing layer conventions, naming, validation, or dependency handling;
- deciding whether holes should be boolean-subtracted from a mesa or placed on a separate exposure layer.

## Output Contract

Finish layout tasks with:

- spec JSON path;
- generated Python path;
- generated GDS path, or the exact reason it was not generated;
- backend used (`gdsfactory`, `gdstk`, or unrun source-only);
- key parameters in nm/um;
- validation results and any remaining fabrication assumptions.

Do not claim a GDS was generated or Tanner/KLayout-opened unless that action actually happened.
