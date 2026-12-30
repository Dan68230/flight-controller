# Attachments

Everything that plugs into the flight controller, where it connects, and what it needs to support. Pins are listed in order from pin 1. "FC" is the flight controller.

This is for a 5-inch quadcopter on a 6S battery (25.2 V full).

| Attachment | Connector | Power from the board | Part chosen |
|---|---|---|---|
| [4-in-1 ESC](#4-in-1-esc) | J4 | None: it supplies the battery voltage | Holybro Tekko32 F4 50A (J4 is wired to match) |
| [Receiver](#receiver) | J2 | 5 V | RadioMaster RP3 V2 (ExpressLRS 2.4 GHz) |
| [Camera](#camera) | J5 | 5 V | Caddx Ant (analog) |
| [Video transmitter](#video-transmitter-vtx) | J6 | 5 V | TBS Unify Pro32 Nano |
| [GPS](#gps) | J7 | 5 V | |
| [Buzzer](#buzzer) | J8 | 5 V | |

## 4-in-1 ESC

Drives the four motors and brings battery power to the board.

| J4 pin | Signal | Direction |
|---|---|---|
| 1 | Battery voltage | ESC to FC |
| 2 | Telemetry | ESC to FC |
| 3 | GND | |
| 4 | Current sense | ESC to FC |
| 5, 6, 7, 8 | Motors 1, 2, 3, 4 | FC to ESC |

- Must be rated for 6S.
- Must have an analog current output that stays under 3.3 V.
- Pin order varies between ESCs. If you use a different one, compare its pinout with J4 before connecting it.
- Solder a low-ESR capacitor, 470 to 1000 µF and 35 V or higher, at the ESC's battery pads.

## Receiver

Receives the stick commands from the radio.

| J2 pin | Signal | Connects to |
|---|---|---|
| 1 | 5 V | 5 V |
| 2 | GND | GND |
| 3 | RX to FC | Receiver TX |
| 4 | TX from FC | Receiver RX |

- Must run from 5 V.
- Must use a non-inverted serial protocol, such as CRSF (used by ExpressLRS and Crossfire). SBUS is inverted, so it won't work directly on this connector.
- Must match the radio's protocol and frequency. The radio is a RadioMaster Pocket (ELRS version).
- The RP3's pads are in a different order (R, T, 5V, −), so wire by label: T to J2 pin 3, R to J2 pin 4.

## Camera

| J5 pin | Signal | Connects to |
|---|---|---|
| 1 | 5 V | 5 V |
| 2 | GND | GND |
| 3 | Video in | Camera video out |

- Must be analog (CVBS, PAL or NTSC). Digital cameras won't work.
- Must run from 5 V. The Caddx Ant accepts 5 to 25 V.
- The Ant's separate 2-pin OSD connector is for its settings menu. It plugs into Caddx's joystick board, not the flight controller.

## Video transmitter (VTX)

Sends the camera picture, with the on-screen display added, to the goggles.

| J6 pin | Signal | Connects to |
|---|---|---|
| 1 | 5 V | Power in |
| 2 | GND | GND |
| 3 | Video out | Video in |
| 4 | SmartAudio | SmartAudio or IRC Tramp |

- **Must run from 5 V.** The Unify Pro32 Nano is rated for 5 to 13 V, so never wire it to the battery. A VTX that needs 7 V or more won't work here.
- Must be analog, and match the goggles.
- Needs SmartAudio or IRC Tramp to change channel and power from the on-screen menu.
- Always attach an antenna before powering it. It also turns on when only USB is plugged in.

## GPS

| J7 pin | Signal | Connects to |
|---|---|---|
| 1 | 5 V | 5 V |
| 2 | GND | GND |
| 3 | GPS to FC | GPS TX |
| 4 | FC to GPS | GPS RX |

- Must run from 5 V and use a serial (UART) connection.
- A built-in compass won't work, because J7 has no I2C pins. The GPS itself still will.

## Buzzer

| J8 pin | Signal | Connects to |
|---|---|---|
| 1 | 5 V | Buzzer + |
| 2 | Switched ground | Buzzer - |

- Must be a 5 V active buzzer, which beeps when it gets power.

## Before connecting anything

- The 5 V supply is shared by the receiver, camera, video transmitter, GPS, buzzer and the board itself. Add up their current once all the parts are chosen.
- Check each part's own pinout, because the order often differs from the connectors here.
- Use a multimeter to check power and GND on each connector before plugging anything in.
- Take the propellers off for testing.
