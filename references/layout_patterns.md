# GDS Layout Patterns

## Source Example Pattern

The user's reference `wangge.py` creates a raised Si mesa/grid unit with internal periodic circular holes:

- Unit body: rectangular mesa on `layer_mask = (1, 0)`.
- Holes: circular polygons arranged inside the mesa.
- Boolean: `mesa - holes`, so the final mask layer keeps the raised/protected region and removes internal holes.
- Array: repeat the unit over a local EBL area, for example `100 um x 100 um`.
- Example dimensions: `hole_diameter = 0.08 um`, `hole_pitch = 0.2 um`, `holes_x = holes_y = 5`, `unit_margin = 0.10 um`, `unit_gap = 0.5 um`.
- Example cell names found in the GDS: `RAISED_MESA_WITH_INTERNAL_HOLES`, `LOCAL_RAISED_GRID_MESA_ARRAY_WITH_HOLES`.

## Parameter Checklist

Ask for or infer:

- structure family: hole array, mesa grid, grating, photonic crystal, metasurface, alignment marks, frame, test matrix;
- units: convert nm to um in the script comments and variables;
- local field size: width/height in um;
- unit geometry: hole diameter, hole pitch, hole count per unit, unit margin, unit gap;
- layers: mask/protect layer, optional frame/observation layer, alignment-mark layers;
- circle resolution: use 24-64 points; 28 points is a good default for sub-100 nm holes when file size matters;
- boolean intent: `A-B` for mesa with holes; separate layer polygons when the process needs a distinct exposure layer instead of an actual boolean subtraction.

## Dependency Strategy

Prefer `gdsfactory` for compatibility with the user's existing script. Use `gdstk` for lighter direct GDS operations when writing new scripts from scratch or when the active Codex Python environment lacks `gdsfactory`.

Before running:

```powershell
python -c "import gdsfactory, numpy"
```

For the lightweight backend:

```powershell
python -c "import gdstk, numpy"
```

If the requested backend is missing, either install into the intended Python environment or provide the generated source file as the deliverable and state that GDS export was not executed.

For Python 3.8, modern `gdsfactory` versions may not install cleanly. Use the Python environment that already runs the user's Tanner/KLayout/GDS scripts when available.

## Validation

Minimum validation:

1. Confirm the `.py` and `.gds` paths.
2. Confirm `.gds` file size is greater than zero.
3. Extract printable strings from the GDS and check expected cell names.
4. Report computed `nx`, `ny`, unit size, unit pitch, and actual patterned area.

Stronger validation when a backend is available:

- read the GDS with `gdstk.read_gds()` or `gdsfactory.import_gds()`;
- list top cells, layers, polygon counts, and bounding boxes;
- open visually in KLayout/Tanner only if GUI access is actually used.

## Naming

Use safe filenames with key dimensions:

```text
raised_grid_mesa_with_internal_holes_D80nm_P200nm_local100um.py
raised_grid_mesa_with_internal_holes_D80nm_P200nm_local100um.gds
```

Keep generated scripts parameterized so the user can edit dimensions later without regenerating from scratch.
