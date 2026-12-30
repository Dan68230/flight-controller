# Active specs

Specs of the current design, taken from the KiCad schematic in `hardware/` (rev 1, including the J4 pin reorder and the move of J6 to 5 V) on 2026-12-29.

These are design values. Nothing has been built or measured yet. Chip ratings are the manufacturer's limits, not tested board limits.

## Overview

| Item | Spec |
|---|---|
| Type | Quadcopter flight controller for an external 4-in-1 ESC |
| MCU | STM32F405RGT6, Cortex-M4F, up to 168 MHz, 1 MB flash, LQFP-64 |
| Battery input | 6S LiPo maximum (25.2 V full), see [Power](#power) |
| Motor outputs | 4 |
| Sensors | Gyro and accelerometer, barometer |
| Video | Analog, with on-screen display |
| Logging | 16 MB onboard flash |
| Serial ports in use | 4 UARTs (receiver, GPS, ESC telemetry, SmartAudio), plus USB |
| Firmware | None chosen or written |
| Board size, mounting, layers, weight | Not set: PCB layout hasn't started |

## Power

| Rail | Source | Design value | Feeds |
|---|---|---|---|
| Battery | J4 pin 1 | 30 V max continuous, set by the SMBJ30A surge protector (D2) | 5 V converter |
| 5 V | LMR51635X buck, 400 kHz | 5.0 V, chip rated 3.5 A | Receiver, camera, video transmitter, GPS, buzzer, both 3.3 V regulators |
| 5 V from USB | USB-C through fuse F1 and diode D1 | 5 V minus the diode drop | Same 5 V rail |
| 3.3 V | AP2112K-3.3 | 3.3 V, chip rated 600 mA | MCU, barometer, OSD, flash, debug header |
| 3.3 V gyro | TPS7A20 | 3.3 V intended, chip rated 300 mA | Gyro only |

- **Battery range:** 6S is the confirmed maximum. A full pack is 25.2 V, which leaves 4.8 V below the 30 V limit. The minimum isn't set.
- **Converter input:** the LMR51635 accepts 4.3 to 60 V, so D2 sets the upper limit.
- **5 V setting:** 0.8 V × (1 + 53.6k / 10.2k) = 5.0 V.
- **External capacitor:** the schematic calls for 470 to 1000 µF, 35 V or higher, low ESR, at the battery pads.
- **Usable current:** the 5 V and 3.3 V budgets depend on L1, heat and layout, and haven't been worked out. The video transmitter now adds to the 5 V load.
- **On USB power:** the video transmitter turns on too, because it shares the 5 V rail. Check its current against F1, D1 and the USB port.

## Sensors, video and storage

| Function | Part | Key specs | Bus |
|---|---|---|---|
| Gyro and accelerometer | ICM-42688-P | Up to ±2000 dps, ±16 g, 32 kHz output rate | SPI1 |
| Barometer | BMP280 | 300 to 1100 hPa, I2C address 0x76 | I2C1 |
| On-screen display | AT7456E | Analog PAL/NTSC, 27 MHz crystal | SPI3 |
| Flash | W25Q128JVS | 128 Mbit (16 MB) | SPI2 |

Video input is terminated with 75 Ω and the output has a 75 Ω series resistor.

## Voltage and current sensing

| Signal | Pin | Scaling |
|---|---|---|
| Battery voltage | PC2 | 10k / 1k divider, 11:1. 25.2 V reads as 2.29 V. Full scale is 36.3 V |
| Current | PC1 | Analog signal from the ESC. Scale depends on the ESC. Input must stay within 3.3 V |

## Connectors

Pins are listed in order from pin 1.

| Ref | Connects to | Pins |
|---|---|---|
| J2 | Receiver | 5 V, GND, RX to FC, TX from FC |
| J4 | 4-in-1 ESC | Battery, telemetry, GND, current sense, motor 1, motor 2, motor 3, motor 4 |
| J5 | Camera | 5 V, GND, video in |
| J6 | Video transmitter | 5 V, GND, video out, SmartAudio |
| J7 | GPS | 5 V, GND, GPS to FC, FC to GPS |
| J8 | Buzzer | 5 V, switched ground |
| DEBUG1 | ST-Link (SWD) | NRST, SWDIO, SWCLK, 3.3 V, GND |
| USB-C1 | USB-C | USB 2.0 data and 5 V input, with USBLC6-2SC6 ESD protection |

J6 pin 1 is the shared 5 V rail, with C35 (100 µF) for the video transmitter, so the transmitter must run from 5 V.

## MCU pin map

Peripheral names are the STM32F405 functions that fit the wiring. Firmware still has to configure them.

| Function | Pins | Peripheral |
|---|---|---|
| Motors 1, 2, 3, 4 | PB4, PB5, PB0, PB1 | TIM3 channels 1, 2, 3, 4 |
| Gyro CS, SCK, MISO, MOSI | PA4, PA5, PA6, PA7 | SPI1 |
| Gyro interrupt | PC4 | GPIO |
| Flash CS, SCK, MISO, MOSI | PB12, PB13, PB14, PB15 | SPI2 |
| OSD CS, SCK, MISO, MOSI | PC15, PC10, PC11, PC12 | SPI3 |
| Barometer SCL, SDA | PB8, PB9 | I2C1 |
| Receiver TX, RX | PA9, PA10 | USART1 |
| ESC telemetry RX | PA3 | USART2 |
| GPS TX, RX | PB10, PB11 | USART3 |
| SmartAudio | PA0 | UART4 |
| USB D-, D+ | PA11, PA12 | USB full speed |
| Current, battery voltage | PC1, PC2 | ADC |
| Buzzer | PC13 | GPIO, drives Q1 |
| LED 1, LED 2 | PC8, PC9 | GPIO, on when high |
| SWDIO, SWCLK | PA13, PA14 | SWD |
| Crystal, 8 MHz | PH0, PH1 | HSE |
| Boot button | BOOT0 | Hold at power-up for the bootloader |

Unused: PA1, PA2, PA8, PA15, PB3, PB6, PB7, PC0, PC3, PC5, PC6, PC7, PC14, PD2.

## Still open

| Item | What's missing |
|---|---|
| PCB | The board file is empty |
| Footprints | 72 of 83 schematic parts have none assigned |
| Gyro regulator | LDO2 is still the generic `TPS7A20xxxDBV`. Pick the 3.3 V version, such as TPS7A2033PDBVR |
| OSD supply | Confirmed, no schematic change needed: the AT7456E runs from 3.3 V here, and its [datasheet](https://www.lcsc.com/datasheet/C82351.pdf) (V1.1, page 2) allows 3.15 to 5.25 V on AVDD, DVDD and PVDD. Still to do in layout: keep its 3.3 V supply above 3.15 V, with 0.1 µF beside each supply pin |
| Unspecified parts | F1, D1, D3, D4, D5 and FB1 have no value or part number. L1 has no current rating, and the capacitors have no voltage ratings |
| Electrical rules check | 28 errors and 31 warnings. 23 of the errors are unused pins without a no-connect marker, and 4 are power-pin errors to review. The last is a leftover `BAT_IN` pin on the Connectors box of the top-level sheet, which can be deleted |

## Sources

Wiring and part values come from the schematic. Ratings were checked from search summaries of these pages, so confirm them in the datasheets before ordering:

- [LMR51635 datasheet](https://ti.com/lit/pdf/SLUSF64)
- [AP2112 datasheet](https://cdn.sparkfun.com/assets/2/e/d/f/2/AP2112_datasheet.pdf)
- [TPS7A20 datasheet](https://www.ti.com/lit/gpn/TPS7A20)
- [ICM-42688-P product page](https://invensense.tdk.com/products/icm-42688-p/)
- [SMBJ30A product page](https://www.diodes.com/part/view/SMBJ30A)
- [AT7456E datasheet](https://www.lcsc.com/datasheet/C82351.pdf) (read directly)
- [MAX7456 datasheet](https://www-cce.cldnet.analog.com/media/en/technical-documentation/data-sheets/MAX7456.pdf)

The STM32F405, BMP280 and W25Q128 figures are standard published values that weren't looked up for this list.
