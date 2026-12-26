# ePaper Picture Frame

## Keep the print files up to date

The files in `print/stl`, `print/png` and `print/zsb` are generated from the Fusion design `ePaper_Rahmen` with the
[AutoExporter](https://github.com/Smengerl/fusion-exporter), expected next to this repository. Never edit them by hand.

**Whenever a printed part changes in Fusion, export again** and commit the result.

With `ePaper_Rahmen` open and active in Fusion, run from the root of this repository:

```bash
../fusion-exporter/fusion_export.py --doc ePaper_Rahmen export --out print \
    --width 800 --height 600 --visual shaded_edges
```

Expected result: 7 STL files, 7 part pictures, `print/zsb/full.png`, `without_print_face` empty:

`frame_higher_clips`, `frame_lower_clips`, `display_backplate`, `esp_box`, `display_cable_box`, `long_grid`, `short_grid`

The same export in the dialog: **Export all parts to print**, chapter *Pictures*: width 800, height 600,
visualization *Shaded, visible edges*, *Transparent background* off.

### Settings kept in the Fusion design

Check them if the result differs (`fusion_export.py --doc ePaper_Rahmen parts`):

- Each of the seven parts has a print bed face (`mark`).
- `_PCB`, `_display`, `_wooden_frame`, `_ESP` and `_light` are excluded from print (`exclude`). A leading `_` alone does not exclude a part.
- Visible: `_wooden_frame`, `display_backplate`, `esp_box`, `display_cable_box`, `_ESP`, `_PCB`; all others hidden. `full.png` shows the visible ones from the current view: set an isometric view from front right above and zoom to fit before exporting.

### After the export

- Look at the pictures. A pale slanted veil over a picture is a Fusion display error: close the design without saving, open it again and repeat.
- Check `git diff --stat`. If an STL changed, slice it again and update weight and print time in `README.md`.
- If a part was added, removed or renamed, update the parts tables, screws and assembly in `README.md`.
- The design is kept read-only (limit of 10 editable documents). If you unlock it for a change, save and lock it again.
