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

## Fitted caps, scaled from the original models

Each size has at least the clearance of the 10AN cap that fit: about 0.22 mm on the major diameter and 0.55 mm on the pitch diameter. The 8, 12 and 16AN originals were stretched 0.5-0.7 % in height, so Z is scaled back to correct the thread pitch.

| Cap | Thread | XY scale | Z scale | Major clearance | Pitch-diameter clearance | Status |
|---|---|---|---|---|---|---|
| 4AN | 7/16-20 | 102.31 % | 100 % | 0.26 mm | 0.55 mm | not printed |
| 6AN | 9/16-18 | 101.52 % | 100 % | 0.22 mm | 0.63 mm | not printed |
| 8AN | 3/4-16 | 101.52 % | 99.30 % | 0.43 mm | 0.55 mm | not printed |
| 10AN | 7/8-14 | 101 % | 100 % | 0.22 mm | 0.55 mm | appears to fit well |
| 12AN | 1 1/16-12 | 100.29 % | 99.50 % | 0.22 mm | 0.58 mm | not printed |
| 16AN | 1 5/16-12 | 100.65 % | 99.40 % | 0.28 mm | 0.55 mm | not printed |

The 3AN original has 0.20 mm on the major diameter but only 0.28 mm on the pitch diameter, so it may be snug. Not changed yet.

## Prints
| Date | Result | Measured / observed | Change for next time |
|---|---|---|---|
| 2026-12-30 | First layers failed (first version of the profile) | Blobs, strings and a gap in the first layers; cause not confirmed | Brim added; first-layer and bottom flow lowered; first layer slowed; fan starts sooner; clean nozzle |
| 2026-12-30 | 10AN cap finished | Slightly too tight; little or no raised edge felt at the seam | Test the 101 % XY model, or chase the thread with a 7/8-14 UNF bottoming tap |
| 2026-12-30 | 10AN cap at 101 % XY finished | Appears to fit well | Use 101 % XY for 10AN caps; test the other sizes separately |
