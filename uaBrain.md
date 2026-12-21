---
title: "uaBrain: ECU module for your own carrier board"
description: "Solder-down rusEFI ECU module for your own carrier board: up to 6 cylinders, dual wideband, dual knock, 2 H-bridges, dual CAN. Specs, edge pins, FAQ."
---
# uaBrain

Solder-down ECU module: the electronics of a full-featured rusEFI ECU on one board, to place on your own carrier or adapter board. [💲 Buy at the rusEFI store](https://www.shop.rusefi.com/shop/p/uabrain)

🔴 __Community support only.__ See the [Support Statement](Support). Ask questions in the [Facebook group](https://www.facebook.com/groups/rusEfi) or on [Discord](Discord).

__New to rusEFI?__ [Start here](Home), then [rusEFI Quick Start](HOWTO-quick-start).

__Software:__ [📦 uaBrain firmware (snapshot)](https://rusefi.com/build_server/rusefi_bundle_uaBrain.zip) · [🆕 rusEFI tuner for Windows (snapshot)](https://rusefi.com/installer/rusEFI_Universal_Updater.exe) · [ℹ️ Release vs Snapshot](Release-Snapshot-Latest-firmware)

![uaBrain rev a, top side](Images/uabrain-pcb.webp)

## Specs

* Pin mapping: [one YAML file per edge connector](https://github.com/rusefi/fw-uaBrain/tree/main/connectors)
* Other rusEFI ECUs: [Hardware](Hardware)

### Ignition and injection

* 6 sequential ignition outputs for smart coils
* 6 sequential injector outputs

### Inputs

* 2 VR inputs: one MAX9924 (the default crank input) and one discrete
* 3 Hall inputs; Hall 3 can also read SENT sensors
* 7 analog inputs and 2 temperature inputs (coolant, intake air)
* 3 button inputs
* [Flex fuel](Flex-Fuel) input
* 2 [knock](knock-sensing) inputs
* Key (ignition) voltage sense
* On-board digital baro sensor

### Outputs

* 10 low-side outputs
* 2 H-bridges: dual [electronic throttle](Electronic-Throttle-Body-Configuration-Guide), electronic throttle and electronic wastegate, or [stepper idle](Idle-Control#stepper-idle-valve-wiring)

### On-board

* Dual LSU 4.9 [wideband controller](rusEFI-Wideband-Controller)
* 2 EGT thermocouple inputs
* Dual [CAN bus](CAN)
* ESP32 Wi-Fi module
* SD card logging
* Accelerometer
* Battery holder for the real-time clock (CR1220)
* USB-C socket, plus USB on edge pins for your carrier board
* STM32F765 microcontroller

### Physical

* 14 castellated 8-pin edge connectors, 112 pins, 2.54 mm pitch; reflow or hand soldering
* Board 131.6 x 86 mm, 4 layers, 4 M3 mounting holes

Not on this board: connectors and enclosure, your carrier board has them. For a ready-to-wire ECU, see [uaEFI](uaEFI).

free open source firmware - support us at <https://www.patreon.com/rusefi>

## Expansion options

| Expansion | What it is |
|---|---|
| On-board MAP sensor | An MPXH6400A sensor on the board, see [on-board MAP](on-board-MAP). The default MAP input is an external sensor on J21-6. |
| On-board igniters | Six IGBT igniters (ISL9V3040) for dumb coils, not fitted |

## uaBrain User Documentation

New to rusEFI? Start with the [Getting Started roadmap](Getting-Started), which walks through the whole path from choosing hardware to a first start.

| Topic | Page |
|---|---|
| Wiring and connections | [Wiring & Connectivity Overview](FAQ-Basic-Wiring-and-Connections) |
| Firmware install and updates | [HOWTO Update Firmware](HOWTO-Update-Firmware), [Release vs Snapshot](Release-Snapshot-Latest-firmware) |
| Trigger setup | [Trigger Configuration Guide](Trigger-Configuration-Guide) |
| On-board wideband | [rusEFI Wideband Controller](rusEFI-Wideband-Controller) |
| Idle control | [Idle Control](Idle-Control), [Stepper Motor](Stepper-Motor) |
| Electronic throttle | [Electronic Throttle Body Configuration Guide](Electronic-Throttle-Body-Configuration-Guide) |
| Building your own board | [Hellen One Platform](Hellen-One-Platform) |
| Logging and diagnostics | [Diagnostics and Logging](Diagnostics-and-Logging) |
| Something is wrong | [Troubleshooting](Troubleshooting) |

## Connectors

The I/O pins are on fourteen castellated 8-pin edge connectors. The firmware calls them J2 to J21; the [KiCad footprint](https://github.com/rusefi/kicad6-libraries/blob/main/hw-uaBrain.kicad_mod) numbers the same pins A1 to P8. The table goes around the board.

| Connector | Footprint pins | Edge | What is on it |
|---|---|---|---|
| [J19](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J19.yaml) | A1-A8 | right | Wideband 1, EGT 1, +12 V raw (wideband heater) |
| [J5](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J5.yaml) | B1-B8 | right | Coils 1-3, injectors 1-3, knock 1, analog ground |
| [J3](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J3.yaml) | C1-C8 | right | VR discrete +/-, Hall 1, low-side 3, +5 V sensor supply, grounds |
| [J8](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J8.yaml) | D1-D8 | right | Low-side 4, aux analog 1, +5 V sensor supply, +3.3 V and +5 V rail outputs, analog ground |
| [J4](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J4.yaml) | E1-E8 | top | H-bridge 1, TPS 1 and 2, coolant temperature, +5 V sensor supply, analog ground |
| [J21](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J21.yaml) | F1-F8 | top | H-bridge 2, aux analog 2, MAP, +5 V sensor supply, analog ground |
| [J16](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J16.yaml) | G1-G8 | top | Intake air temperature, Hall 2, CAN 2, low-side 7 and 8, ground |
| [J13](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J13.yaml) | H1-H8 | top | Wideband 2, EGT 2, +12 V raw (wideband heater) |
| [J14](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J14.yaml) | J1-J8 | top | Coils 4-6, injectors 4-6, knock 2, analog ground |
| [J18](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J18.yaml) | K1-K8 | top | VR MAX9924 +/-, Hall 3 (SENT), low-side 5, +5 V sensor supply, grounds |
| [J20](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J20.yaml) | L1-L8 | left | Low-side 6, button 3, +5 V sensor supply, +3.3 V and +5 V rail outputs, analog ground |
| [J15](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J15.yaml) | M1-M8 | left | +12 V power, key voltage sense, ground, low-side 1, 2, 9 and 10 |
| [J2](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J2.yaml) | N1-N8 | left | PPS 1 and 2, CAN 1, buttons 1 and 2, +5 V sensor supply, analog ground |
| [J10](https://github.com/rusefi/fw-uaBrain/blob/main/connectors/J10.yaml) | P1-P8 | left | PROG button, USB, flex fuel, +5 V sensor supply, grounds |

![uaBrain rev a, bottom side with the SD card slot](Images/uabrain-pcb2.webp)

### Power and USB

* +12 V power on J15-1, ground on J15-3 and J15-4
* Key (ignition) voltage sense on J15-2
* USB on J10-2 (VBUS), J10-3 (D-), J10-4 (D+), for a USB socket on your carrier board. The board also has its own USB-C socket.
* PROG button input on J10-1

### Wideband sensors

Bosch LSU 4.9 sensors, not included.

| LSU 4.9 sensor pin | Signal | Wideband 1 | Wideband 2 |
|---|---|---|---|
| 1 | Ip | J19-3 | J13-3 |
| 2 | Vm | J19-4 | J13-4 |
| 3 | Heater - | J19-5 | J13-5 |
| 4 | Heater + | J19-6 (+12 V raw) | J13-6 (+12 V raw) |
| 5 | CalR | J19-2 | J13-2 |
| 6 | Vs (Un) | J19-1 | J13-1 |

## Technical Details

[Schematics rev a](https://github.com/rusefi/rusefi_documentation/raw/master/Hardware-files/Hellen/hw-uaBrain-a-schematic.pdf)

Firmware source: [fw-uaBrain](https://github.com/rusefi/fw-uaBrain)

KiCad footprint and symbol for your carrier board: [hw-uaBrain.kicad_mod](https://github.com/rusefi/kicad6-libraries/blob/main/hw-uaBrain.kicad_mod), [hw-uaBrain.kicad_sym](https://github.com/rusefi/kicad6-libraries/blob/main/hw-uaBrain.kicad_sym)

[Hellen One](Hellen-One-Platform) modules used: mega-mcu100-f7 (CPU), knock x2, vr-discrete, vr-max9924, motor-driver, wbo x2, can

## FAQ

### Buying

*__Q:__ What else do I need besides the module?*  
__A:__ A carrier board with connectors for your harness, see the [KiCad footprint](#technical-details). Bosch LSU 4.9 sensors for the wideband channels, thermocouples for EGT, and tuning software: rusEFI tuner (free) or TunerStudio (license recommended).

### Engine compatibility

*__Q:__ Which engines is it for?*  
__A:__ Engines up to 6 cylinders with sequential fuel and spark: 6 injector outputs and 6 ignition outputs.

*__Q:__ Can I use dumb coils?*  
__A:__ The ignition outputs are for smart coils. The board has places for six on-board igniters, not fitted, see [Expansion options](#expansion-options).

### Hardware and features

*__Q:__ Where is the mating footprint?*  
__A:__ [hw-uaBrain.kicad_mod](https://github.com/rusefi/kicad6-libraries/blob/main/hw-uaBrain.kicad_mod), symbol [hw-uaBrain.kicad_sym](https://github.com/rusefi/kicad6-libraries/blob/main/hw-uaBrain.kicad_sym)

## Related pages

* [Hardware](Hardware) - rusEFI ECUs and how to choose one
* [uaEFI](uaEFI) - ready-to-wire ECU for up to 6 cylinders
* [uaEFI 121](uaefi121) - ECU with one 121-pin automotive plug and a metal enclosure option
* [super-uaEFI](super-uaEFI) - ECU with 120-pin Superseal plugs
* [Hellen One Platform](Hellen-One-Platform) - the modules uaBrain is built from

🔴 [Commercial Support](https://www.shop.rusefi.com/shop/p/details-about-rusefi-ecu-technical-support) 🔴
