# NISH badge — FreeCAD import & extrude guide

![Badge preview](NISH_badge_keyring_preview.png)

The artwork is already a **single closed profile** (one outer boundary plus the eyelet hole and
the letter/frame counters). You do not trace or redraw anything in FreeCAD — you import the SVG
and extrude the filled face.

## Files

| File | What it is |
|---|---|
| `NISH_badge_keyring.svg` | The model profile: one `<path>`, millimetre units, filled (`evenodd`) |
| `NISH_badge_keyring_path_mm.txt` | The bare `d="…"` string (same geometry) if you want to script it |
| `NISH_badge_keyring_preview.png` | Render of the final geometry (shown above) |
| `NISH_badge_keyring.FCStd` | **Ready-made FreeCAD document** — Body containing the `NISH Profile` sketch + a 3 mm `Pad` |
| `NISH_badge_keyring.stl` | **Ready-to-slice STL** (3 mm thick, binary, 168,972 facets, watertight solid) |

If you just want to print it, slice `NISH_badge_keyring.stl` and skip everything below.
Open `NISH_badge_keyring.FCStd` if you want to change the thickness or scale.

## At a glance

- **Overall size:** ≈ **38.5 × 67.2 mm** (badge body is 60 mm tall; the eyelet adds ~7 mm on top)
- **Eyelet:** outer ⌀ 8 mm, **hole ⌀ 4.35 mm**, ring wall ≈ 1.8 mm — fits standard split rings
  (25 mm ring, 1.6–2 mm wire) and 4 mm cord
- **Minimum wall/line width:** ≈ 0.6–0.9 mm (fine linework ~0.8–0.9 mm, short serif details ~0.6 mm)
- **Units:** millimetres; the SVG has real-world `width`/`height`, so it imports at true scale
- **Orientation:** standard SVG (y down); FreeCAD flips Y on import, so it lands upright
- **Verified in FreeCAD 1.1.4:** imports as a valid `Face` with 26 closed wires,
  area ≈ 741.7 mm²; a 3 mm Pad produces one valid solid (≈ 2225 mm³); the exported STL is a
  manifold solid (168,972 facets)

---

## Route A — Part Design (Sketcher) + Pad

This is the workflow you asked for. FreeCAD cannot import SVG straight into a Sketch, so the
Draft workbench converts the imported face into a sketch first.

1. Start FreeCAD and create a new document (**File → New**, Ctrl+N).
2. Activate the **Draft** workbench (workbench selector, top toolbar). The SVG importer ships
   with Draft, so it must have been loaded once.
3. **File → Import…** (Ctrl+I) and choose `NISH_badge_keyring.svg`.
   A `Path` object (`Part::Feature`) appears — it is already a filled face with holes.
4. With the Draft workbench active and `Path` selected, run
   **Modification → Draft to Sketch** (also the **Draft to Sketch** toolbar button).
   - Wait ~20–30 s. The profile has ≈ 1,355 edges; this is normal for a traced artwork.
   - You get a `Sketch` object containing the whole outline.
5. Switch to **Part Design** and click **Create body**. A `Body` with an Origin appears.
6. Move the sketch into the body: drag `Sketch` onto `Body` in the Model tree, or right-click
   the sketch → **Move object to other body → Body**. The sketch must be *inside* the body for
   Pad to work.
7. Select the sketch → **Part Design → Pad**. Set **Length = 3 mm** (2.5–3 mm recommended).
   If the material grows into the wrong direction, toggle **Reversed**. Click **OK**.
8. Check the result: one solid. Switch the view to wireframe/transparent to confirm the eyelet
   hole and all counters are open through-holes.
9. Export for printing: select the `Body` (or the `Pad`) → **File → Export…** →
   file type **STL** (or 3MF) → save.

> Do not try to constrain or edit the sketch element by element. It is a dense traced profile —
> the intended workflow is to pad it as-is.

---

## Route B — Part workbench (fastest, no sketch)

If you only need the solid, skip the sketch conversion:

1. Do steps 1–3 above (import the SVG).
2. Switch to **Part** workbench, select `Path`.
3. **Part → Extrude…** → set **Length = 3 mm**, tick **Create solid** → **OK**.
4. Export the resulting solid as STL.

This avoids the ~25 s Draft-to-Sketch conversion.

---

## Route C — Python console (scripted, reproducible)

```python
import FreeCAD as App, Part, importSVG

doc   = importSVG.open("/home/v01d/Pictures/Screenshots/NISH_badge_keyring.svg")
face  = doc.Objects[0].Shape.Faces[0]          # already a valid filled face
solid = face.extrude(App.Vector(0, 0, 3.0))     # 3 mm tall
solid.exportStep("/tmp/nish_badge.step")
```

---

## Print settings (FDM)

- **Nozzle:** 0.4 mm (required — the finest details are ~0.6 mm wide; a 0.6 mm nozzle will merge them)
- **Layer:** 0.1–0.2 mm
- **Walls:** 3 perimeters; **infill** 15–20 % is enough (it is mostly perimeter geometry)
- **Supports:** none — print flat on the build plate
- **Material:** PLA or PETG
- **Resin printers:** work well too; the eyelet hole and counters drain cleanly

The part is a flat-backed openwork plaque: the artwork itself is solid, the white areas are
through-voids. Print it flat so every line sits directly on the bed.

## Keyring

- Thread a standard split ring through the **⌀ 4.35 mm** eyelet, or 4 mm paracord.
- If you need a bigger hole, scale the whole badge (see below) — the ring wall scales with it.

## Changing the size

Uniformly scale the SVG header (all three numbers together):

```xml
width="38.2949mm" height="67.0909mm"
viewBox="-19.1474 -33.5455 38.2949 67.0909"
```

Multiply `width`, `height`, and the two viewBox spans by the same factor (leave the viewBox
origin at those values). Alternatively, scale the imported object with **Draft → Scale**.

Keep the scale sane: below ~30 mm width the 0.6 mm details drop under FDM resolution.

## Troubleshooting

| Problem | Fix |
|---|---|
| No SVG entry in File → Import | Load the Draft workbench once; check **Edit → Preferences → Import-Export → SVG** and enable the importer |
| "Draft to Sketch" is greyed out | Select the imported `Path` object first |
| Pad fails / is empty | The sketch is not inside the Body — repeat step 6; then recompute (Ctrl+R) |
| Pad goes the wrong way | Tick **Reversed** in the Pad task panel |
| Draft to Sketch is slow | Expected for ≈ 1,355 edges; use Route B instead |
| Fillet fails | This outline has 26 wires and thousands of curved edges; skip fillets, or fillet only the outer boundary with a small radius |
| Imported object looks mirrored/rotated | It does not — the Draft SVG importer flips Y so the badge is upright in FreeCAD |

## What was changed relative to the screenshot

- Traced at 8× resolution and the hairline raster breaks were welded, so every element of the
  design is one connected printable shape.
- Smoothed and thickened: the thinnest original strokes (0.41 mm) are now ≈ 0.8 mm; short serif
  details are ≈ 0.6 mm; main lines and letter stems are 0.9–1.5 mm.
- Added an eyelet at the top: Ø 8 mm ring with a Ø 4.35 mm hole, blended into the top dot.
- Removed pinhole tracing artifacts (< 0.5 mm²) so they don't become unprintable holes.
