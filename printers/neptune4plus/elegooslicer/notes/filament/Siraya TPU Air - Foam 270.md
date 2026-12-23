# Siraya TPU Air - Foam 270 (filament)

- **Parent:** `Elegoo TPU 95A @EN4 Series`
- **Status:** active
- **Used by:** ice fishing rod grip (printed foaming-TPU grip, 1-1/8 in straight, cord wrap)
- **Origin:** Claude chat "Printed ice fishing rod" (2026-12-23); design: https://claude.ai/artifact/Tpdvz2ohSC83BW4LrW2HGA

## Purpose
Maximum-foam TPU Air on the Neptune 4 Plus: the softest, lightest part this filament makes. Same base as Dense 240, at the top of Siraya's temperature range.

## Settings changed (vs. parent)

| Setting | Parent / before | Value | Why |
|---|---|---|---|
| Nozzle temp (first / other layers) | stock TPU | 270 / 270 °C | Top of Siraya's 230–270 °C range: most foam (~63A per datasheet). |
| Flow ratio | — | **0.45** | Hollow 20×20×10 mm cube, 2 walls, target 0.84 mm. Started at 0.32 (scaled from our 240 °C result: Siraya 0.53 at 270 × our 0.53/0.875 ratio). Measured walls: flow 0.32 → ~0.030 in (0.77 mm); 0.35 → ~0.030 in; **0.45 → ~0.033 in (0.84 mm), fused and clean**. |
| Bed (hot plate / textured, all layers) | stock | 40 °C | As Dense 240. Glue stick as release on PEI. |
| Fan min / max, off for first layer | stock | 100 / 100 %, 1 layer | As Dense 240. |
| Retraction / Z-hop | stock | 0 / 0 | No retraction at 240 °C and above. |
| Max volumetric speed | stock | 4 mm³/s | As Dense 240. |
| Min layer time | stock | 8 s | As Dense 240. |
| Density | — | 0.88 | Copied from Dense 240; weight/cost estimate only. Weigh a print to correct. |

## Lessons
- **Wall width did not scale with flow below ~0.45.** 0.32 and 0.35 gave the same ~0.77 mm wall: the foam seems to swell starved lines out to a minimum width. The proportional formula (flow × 0.84 ÷ wall) undershot. At max foam, bracket with a clearly higher flow instead of trusting one calculation.
- Spool was dried before calibration; walls varied only ±0.001 in, so moisture looked under control.
