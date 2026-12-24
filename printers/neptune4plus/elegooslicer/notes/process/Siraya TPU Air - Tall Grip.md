# Siraya TPU Air - Tall Grip (process)

- **Parent:** `0.20mm Standard @Elegoo N4Plus 0.4 nozzle`
- **Status:** testing
- **Used by:** ice fishing rod grip (~200 mm tall, 28.6 mm OD, printed standing on its butt end) and its 50 mm fit-test section
- **Origin:** Claude chat "Printed ice fishing rod" (2026-12-23); design: https://claude.ai/artifact/Tpdvz2ohSC83BW4LrW2HGA
- **Pair with:** `Siraya TPU Air - Foam 270` filament

## Purpose
Tall, thin, soft TPU part on the bed-slinger Neptune in a drafty hangar. Built from the Stab Cover settings, made gentler so the top of the part doesn't sway.

## Settings changed (vs. parent)

| Setting | Parent / before | Value | Why |
|---|---|---|---|
| Wall loops | stock | 3 | Grip design: 3 walls + infill gives an even squish. |
| Sparse infill | stock | **30 %** gyroid (was 25 %) | Gyroid compresses evenly in all directions. 25 % felt a little too soft/fluffy in the first printed grip (2026-12-23), so raised to 30 %. Raise for firmer, lower for softer. |
| Top / bottom shell layers | stock | 4 / 4 | Ends are thin rings around the bore. |
| Brim | stock | 8 mm outer only, 0.1 mm gap | Widens a 28.6 mm footprint for a ~200 mm part. |
| Skirt | stock | 1 loop, 4 mm | Priming. |
| Draft shield | — | **disabled** | Was enabled in the first version: it made the skirt a full-height single-line wall, too flimsy in foamed TPU (could fold into the part or catch the nozzle). Block drafts with plywood/cardboard instead. |
| Seam | stock | aligned | After slicing, drag it to the top of the grip, opposite the reel slot. |
| Avoid crossing walls | stock | on | Keeps ooze inside the part (no retraction). |
| Speeds (walls / infill / top / gap / small perimeters) | stock | 25–30 mm/s, first layer 20 | TPU Air speeds, as Stab Cover. |
| Travel speed | stock | 150 | Less shake on a tall part. |
| Accel default / outer / inner / infill / solid / top / travel / first layer | stock | 1500 / 1000 / 1500 / 1500 / 1500 / 1000 / 1500 / 500 | The bed moves in Y; low acceleration keeps the tall soft part from rocking. Drop toward 800 if it sways. |
| Line widths | stock | 0.42 (first layer 0.5) | Matches the flow-cube calibration (2 × 0.42 = 0.84 mm). |
| Supports | stock | off | Cord underside is 45°; bore is vertical. |

## To verify
- First full grip printed 2026-12-23 at 25 % with Foam 270: came out well, slightly too soft; bore (12.7 mm) slid on a bit loose, so the CAD bore is now 12.6 mm. Reprint at 30 % to confirm.
- First print of the 50 mm fit-test section and the full grip. Watch the first 20–30 mm for sway or nozzle bumps.
