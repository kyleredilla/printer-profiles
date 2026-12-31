# PETG 0.15 mm - AN caps (print profile)

- **Built from:** "Siraya Tech TPU Air 0.2 mm" (itself a copy of stock PETG 0.2 mm); TPU-only changes removed
- **Material:** PETG - FS3 245C Small Parts
- **Status:** testing. First version failed in the first layers on 2026-12-30, so the settings below were revised. A 10AN cap was finished later that day but was slightly tight, which matches a model with no thread clearance. See `jobs/an-caps-plugs/NOTES.md`.

| Setting | Stock PETG | Value | Why |
|---|---|---|---|
| Layer height | 0.2 | 0.15 mm | Thread flanks |
| Walls | 2 + 1 | 2 + 8 | Solid sections up to about 8 mm; fewer leak paths |
| Top / bottom layers | 5 / 3 | 10 / 10 | Solid cap ends up to about 3 mm |
| Outer / inner wall | 200 / 300 | 60 / 90 mm/s | Thread accuracy and bonding |
| First layer | 50 | 20 mm/s | Adhesion |
| First layer flow | 1.10 | 1.00 | Less plastic for the nozzle to drag |
| Bottom layer flow | 1.00 or not recorded | 0.95 | Ten solid layers build up any excess |
| Brim | off | 5 loops | Small contact area |
| Overhangs | 50-150 | 10-40 mm/s | 60° thread flanks |
| Coasting | on | off | Avoid gaps at the seam |
| Avoid crossing perimeters | not recorded | on | Fewer strings inside threads |
| Clog sensor commands | none | none | Removed the TPU override; sensor stays on |

Pressure advance is stock PETG 0.06. Leave both "Adjust seam" settings off so the seam should stack in one line.
