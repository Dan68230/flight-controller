# Libraries

Symbols and footprints for parts that aren't in KiCad's built-in libraries. The project in `hardware/` looks for them here.

| Part | Symbol | Footprint |
|---|---|---|
| LMR51635 (buck converter) | `symbols/LMR51635.kicad_sym` | `footprints/LMR51635.pretty/` |
| ICM-42688-P (gyro and accelerometer) | `symbols/ICM-42688-P.kicad_sym` | `footprints/ICM-42688-P.pretty/` |
| AT7456E (video overlay) | `symbols/AT7456E.kicad_sym` | Not added yet |

These files came from CAD download sites, so they aren't included in this repository. To use them, download the KiCad files for each part and save them with the names above.

The schematic opens without them, because every symbol it uses is also stored in the schematic files. All other parts use KiCad's built-in libraries.
