# ePaper Picture Frame

## Where the files come from

| Files | Source |
| ----- | ------ |
| `print/stl`, `print/png`, `print/zsb`, `print/front.png`, `back.png`, `iso.png` | Fusion design `ePaper_Rahmen`, [AutoExporter](#keep-the-print-files-up-to-date) |
| `print/assembly.gif` | Fusion design `ePaper_Rahmen`, storyboard in the workspace *Animation* |
| `print/fusion_export.f3z` | Fusion design `ePaper_Rahmen`, *File > Export*, type *f3z* |
| `print/photos` | photos |

After a change of the design, renew all files that come from it.

## Keep the print files up to date

The files in `print/stl`, `print/png` and `print/zsb` and the renderings `print/front.png`, `back.png` and `iso.png` are generated from the Fusion design `ePaper_Rahmen` with the
[AutoExporter](https://github.com/Smengerl/fusion-exporter), expected next to this repository. Never edit them by hand.

**Whenever something changes in Fusion that shows in a part or a picture, export again** and commit the result.

With `ePaper_Rahmen` open and active in Fusion, run from the root of this repository:

```bash
../fusion-exporter/fusion_export.py --doc ePaper_Rahmen export --out print \
    --width 800 --height 600 --visual shaded_edges --render-dir .
```

Expected result: 7 STL files, 7 part pictures, `print/zsb/full.png`, 3 renderings, `without_print_face` empty:

`frame_higher_clips`, `frame_lower_clips`, `display_backplate`, `esp_box`, `display_cable_box`, `long_grid`, `short_grid`

The same export in the dialog: **Export all parts to print**, chapter *Pictures*: width 800, height 600,
visualization *Shaded, visible edges*, *Transparent background* off; chapter *Renderings*: 800 x 600, subfolder `.`.

`--render-dir .` matters: without it the renderings go to `print/rendering/` and the pictures in the README stay old.
A rendering can fail with `render job doesn't exist`; run the export again.

### Settings kept in the Fusion design

Check them if the result differs (`fusion_export.py --doc ePaper_Rahmen parts`):

- Each of the seven parts has a print bed face (`mark`).
- `_PCB`, `_display`, `_wooden_frame`, `_ESP` and `_light` are excluded from print (`exclude`). A leading `_` alone does not exclude a part.
- Visible: `_wooden_frame`, `display_backplate`, `esp_box`, `display_cable_box`, `long_grid`, `short_grid`, `_ESP`, `_PCB` and all screws; all others hidden. `full.png` shows the visible ones from the current view: before exporting set an isometric view from behind with `long_grid` on the far side (camera towards -x, +y, +z) and zoom to fit.
- Named views, one rendering each (`fusion_export.py --doc ePaper_Rahmen views`). `long_grid` is at the top of all pictures. Screws need the grids shown, otherwise six of them float.
  - `front`: with display and `_light`, without screws.
  - `back`, `iso`: with grids and screws, without `_display` and `_light`.
- Bought parts: `_ESP` (driver board Rev 3 with USB-C), `_PCB` (adapter board with both cables) and `_display` (7.5 inch panel B)
  follow the [dimension](https://www.waveshare.com/e-paper-esp32-driver-board.htm) [drawings](https://www.waveshare.com/7.5inch-e-paper-b.htm)
  of Waveshare. Heights, board thickness and the course of the cables (`..._angenommen`) are assumed.
- `_light` is a glowing sphere behind the camera of `front` (z = -600 mm, 170000 cd/m²). Closer to the frame it covers the picture.

### After the export

- Look at the pictures. A pale slanted veil over a picture is a Fusion display error: close the design without saving, open it again and repeat.
- Check `git diff --stat`. If an STL changed, slice it again and update weight and print time in `README.md`.
- If a part was added, removed or renamed, update the parts tables, screws and assembly in `README.md`.
- Compare the parts and screws with `fusion_export.py --doc ePaper_Rahmen bom`. The design models the four adapter board screws as M2x5, `README.md` lists M2 6mm. Both fit: there is more than 1 mm of space below the screw tips.
- The design is kept read-only (limit of 10 editable documents). If you unlock it for a change, save and lock it again.
