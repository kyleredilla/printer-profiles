# PETG - FS3 245C Small Parts (plastic material)

- **Built from:** the TPU Air material file, with the recorded stock PETG values restored, then tuned
- **Status:** testing. Fan-off height was shortened after a failed first print on 2026-12-30. Flow is not calibrated.

| Setting | Stock PETG | Value | Why |
|---|---|---|---|
| Nozzle / first layer | 250 | 245 / 250 °C | Less stringing; hotter first layer sticks better |
| Bed | 75 | 75 °C | Stock |
| Flow | 1.00 | 1.00 | Stock; calibrate per spool |
| Retraction speed / travel length | 20 / 1 | 30 mm/s / 1 mm | Manual: 0.8-1.2 mm at 30-40 mm/s |
| Z-hop | 0.4 | 0.2 mm | Less stringing |
| Fan regular / max | 20 / 80 | 30 / 60 % | Cools threads without weakening layer bonds much |
| Fan-off height | not recorded (TPU file: 1 mm) | 0.4 mm | Small layers stayed too hot |
| Max volumetric speed | 25 | 12 mm³/s | Conservative limit |

`Manufacturer` is "Generic". Values without a recorded stock PETG value were inherited from the TPU file.
