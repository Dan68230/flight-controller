# Flight Controller

A basic drone flight controller built around the STM32F405, designed in KiCad 10.

> **Status:** work in progress. The schematic is drafted and PCB layout hasn't started. Nothing has been built or tested yet.

![Top-level schematic](docs/schematic-overview.png)

The full schematic is in [docs/schematic.pdf](docs/schematic.pdf).

## Main parts

| Function | Part |
|---|---|
| MCU | STM32F405RGT6 |
| Gyro and accelerometer | ICM-42688-P (SPI) |
| Barometer | BMP280 (I2C) |
| Video overlay (OSD) | AT7456E (SPI) |
| Flash memory | W25Q128JVS (SPI) |
| 5 V supply | LMR51635 buck converter |
| 3.3 V supply | AP2112K-3.3 |
| Gyro 3.3 V supply | TPS7A20 |
| USB | USB-C with USBLC6-2SC6 ESD protection |

There are also connectors for a 4-in-1 ESC, GPS, camera, video transmitter, receiver and buzzer.

## Repository layout

```
hardware/   KiCad project: open flight-controller.kicad_pro
docs/       Schematic PDF and overview image
```

| Sheet | Contents |
|---|---|
| `flight-controller.kicad_sch` | Top level: how the sheets connect |
| `Power.kicad_sch` | Battery input, 5 V and 3.3 V supplies, USB-C |
| `MCU.kicad_sch` | STM32F405, crystal, boot and debug |
| `Sensors.kicad_sch` | Gyro, barometer and gyro supply |
| `Connectors.kicad_sch` | OSD, flash, buzzer and external connectors |
| `ESC.kicad_sch` | ESC connector |

## Opening the project

You need KiCad 10 or later. The schematic opens without any extra libraries, because its symbols are stored in the schematic files.

The LMR51635 and ICM-42688-P symbols and footprints came from the parts' CAD downloads and aren't included here. KiCad may warn that those libraries are missing. To use them, download the KiCad files for each part and save them in `hardware/libraries/vendor/` as:

- `LMR51635.kicad_sym` and `LMR51635.pretty/`
- `ICM-42688-P.kicad_sym` and `ICM-42688-P.pretty/`
