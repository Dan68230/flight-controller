# Flight Controller

A basic drone flight controller built around the STM32F405, designed in KiCad 10.

> **Status:** work in progress. The schematic is drafted and PCB layout hasn't started. Nothing has been built or tested yet.

![Top-level schematic](docs/schematic-overview.png)

The full schematic is in [docs/schematic.pdf](docs/schematic.pdf). See also the [specs](docs/SPECS.md) and the [parts that plug into it](docs/ATTACHMENTS.md).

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

## Connectors

| Ref | Connects to | Pins, in order |
|---|---|---|
| J2 | Receiver | 5 V, GND, RX to FC (PA10), TX from FC (PA9) |
| J4 | 4-in-1 ESC | Battery, telemetry, GND, current sense, motors 1 to 4 |
| J5 | Camera | 5 V, GND, video in |
| J6 | Video transmitter | 5 V, GND, video out, SmartAudio |
| J7 | GPS | 5 V, GND, GPS to FC, FC to GPS |
| J8 | Buzzer | 5 V, switched ground |
| DEBUG1 | ST-Link (SWD) | NRST, SWDIO, SWCLK, 3.3 V, GND |
| USB-C1 | USB-C | USB 2.0 data and 5 V power |

## Repository layout

```
hardware/   KiCad project: open flight-controller.kicad_pro
libraries/  Symbols and footprints for parts KiCad doesn't include
docs/       Schematic PDF, overview image, specs and attachments
```

| Sheet | Contents |
|---|---|
| `flight-controller.kicad_sch` | Top level: how the sheets connect |
| `Power.kicad_sch` | Battery input, 5 V and 3.3 V supplies, USB-C |
| `MCU.kicad_sch` | STM32F405, 8 MHz crystal, boot button and SWD debug |
| `Sensors.kicad_sch` | Gyro, barometer and gyro supply |
| `Connectors.kicad_sch` | OSD, flash, buzzer and external connectors |
| `ESC.kicad_sch` | ESC connector |

## Opening the project

You need KiCad 10 or later. The schematic opens without any extra libraries, because its symbols are stored in the schematic files.

Three parts use symbols or footprints from outside KiCad. KiCad may warn that those libraries are missing. See [libraries/README.md](libraries/README.md) for what they are and where to put them.
