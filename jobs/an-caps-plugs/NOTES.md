# AN caps and plugs (maintenance and storage covers)

- **Printer / slicer:** FibreSeeker 3, right plastic nozzle / Rocket Slicer
- **Material (filament / plastic preset):** PETG - FS3 245C Small Parts
- **Process / print profile:** PETG 0.15 mm - AN caps
- **Models:** "AJ AN fittings one file" STL set, not stored here. It has 98 files but only 14 shapes; `obj_85` to `obj_98` are one full set (3, 4, 6, 8, 10, 12 and 16AN, cap and plug).

Not for flight or pressurized lines. Fit only to cool engines.

## Job-specific changes (not in the base profiles)
- 10AN cap: X and Y scaled to 101 %, Z left at 100 % so the thread pitch is unchanged.
- Print caps closed end down and plugs flange down. Use a thin coat of glue stick on the plate.
- Leave both seam adjustments off, so the seam should stack in one line. Check the preview.

## 10AN cap thread, measured from the models

| | Original | 101 % XY |
|---|---|---|
| Major diameter | 22.225 mm (nominal 7/8-14, no clearance) | 22.447 mm |
| Minor diameter | 20.57 mm | 20.77 mm |

Clearance differs between sizes, so test each one before scaling it.

## Prints
| Date | Result | Measured / observed | Change for next time |
|---|---|---|---|
| 2026-12-30 | First layers failed (first version of the profile) | Blobs, strings and a gap in the first layers; cause not confirmed | Brim added; first-layer and bottom flow lowered; first layer slowed; fan starts sooner; clean nozzle |
| 2026-12-30 | 10AN cap finished | Slightly too tight; little or no raised edge felt at the seam | Test the 101 % XY model, or chase the thread with a 7/8-14 UNF bottoming tap |
| 2026-12-30 | 10AN cap at 101 % XY finished | Appears to fit well | Use 101 % XY for 10AN caps; test the other sizes separately |
