---
title: "super-uaEFI: ECU with 120-pin Superseal plugs"
description: "uaEFI sibling ECU with extra Lua memory, dual wideband, dual electronic throttle and the same 120-pin Superseal plugs as rusEFI Huge. Specs, pinout, FAQ."
---
# super-uaEFI

A sibling of [uaEFI 121](uaefi121) with STM32F7 for larger Lua scripts and motorsport Superseal headers. [💲 Buy at the rusEFI store](https://www.shop.rusefi.com/shop/p/super-uaefi)

🔴 __Community support only.__ See the [Support Statement](Support). Ask questions in the [Facebook group](https://www.facebook.com/groups/rusEfi) or on [Discord](Discord).

__New to rusEFI?__ [Start here](Home), then [rusEFI Quick Start](HOWTO-quick-start).

__Software:__ [📦 super-uaEFI firmware (release)](https://github.com/rusefi/rusefi/releases/latest/download/rusefi_bundle_super-uaefi.zip) · [🆕 rusEFI tuner for Windows (snapshot)](https://rusefi.com/installer/rusEFI_Universal_Updater.exe) · [ℹ️ Release vs Snapshot](Release-Snapshot-Latest-firmware)

![super-uaEFI with plastic enclosure](Images/super-uaefi-featured.webp)

## Specs

* [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/super-uaefi/)
* One of  [universal units we offer](Hardware)

### Ignition and injection

* 6 sequential ignition outputs, smart coils by default; on-board IGBT igniters can be added to drive legacy coils
* 8 sequential injector outputs

### Inputs

* 2 VR inputs: one MAX9924 (the default crank input) and one discrete
* 3 Hall inputs; Hall 2 and Hall 3 can also read SENT sensors
* [Flex fuel](Flex-Fuel) input
* 4 switch inputs; one of them also works as an analog input
* 7 analog inputs and 2 temperature inputs (coolant, intake air)
* [Knock](knock-sensing) input
* On-board digital baro sensor

### Outputs

* 2 H-bridges: dual [electronic throttle](Electronic-Throttle-Body-Configuration-Guide), [stepper idle](Idle-Control#stepper-idle-valve-wiring) or electronic wastegate
* 6 low-side outputs: 3 general purpose and 3 set up by default for fuel pump, main relay and fan; 2 of them are always-hot capable
* One 2 A high-side output

### On-board

* Dual LSU 4.9 [wideband controller](rusEFI-Wideband-Controller)
* Option to use on-board removable SD card
* One [CAN bus](CAN)
* USB, see [USB](#usb)
* Extra memory for [Lua scripts](Lua-Scripting): 25000 bytes, against 8000 on most boards

### Physical

* 120-pin Superseal connector, four plugs, see [Connectors](#connectors)
* Plastic enclosure option, see [Models](#models)
* Comes WITHOUT waterproofing considerations - please add your own potting!

Not on this board: more than 6 ignition outputs, a second CAN bus. For these, see [rusEFI Huge](rusEFI-Huge).

free open source firmware - support us at <https://www.patreon.com/rusefi>

## Models

The store sells two models.

| | Naked PCB | With plastic enclosure |
|---|---|---|
| Enclosure | none; if you got naked you can print your own: [enclosure files](https://github.com/rusefi/rusefi_documentation/tree/master/Hardware-files/Hellen/super-uaefi) | plastic enclosure, photo at the top of the page |
| USB | mini USB socket on the board | USB-B socket in the enclosure, see [USB](#usb) |

For a metal enclosure, see [uaEFI 121](uaefi121).

![super-uaEFI naked PCB](Images/super-uaefi-pcb.webp)

## Expansion options

These are not fitted on a standard unit.

| Expansion | What it does |
|---|---|
| On-board IGBT igniters | Drive legacy (dumb) coils. Many parts would work, we like ISL9V3040D3ST |
| On-board [MAP sensor](on-board-MAP) | Manifold pressure without an external sensor |
| On-board EGT | Exhaust gas temperature input on pins 27C and 28C |

## super-uaEFI User Documentation

super-uaEFI is a variation of uaEFI 121, so much of the [uaEFI 121](uaefi121) page applies. First steps: [Getting Started](Getting-Started).

| Topic | Page |
|---|---|
| Wiring and connections | [Wiring & Connectivity Overview](FAQ-Basic-Wiring-and-Connections) |
| Firmware install and updates | [HOWTO Update Firmware](HOWTO-Update-Firmware), [Release vs Snapshot](Release-Snapshot-Latest-firmware) |
| Trigger setup | [Trigger Configuration Guide](Trigger-Configuration-Guide) |
| On-board wideband | [rusEFI Wideband Controller](rusEFI-Wideband-Controller) |
| Idle control | [Idle Control](Idle-Control), [Stepper Motor](Stepper-Motor) |
| Electronic throttle | [Electronic Throttle Body Configuration Guide](Electronic-Throttle-Body-Configuration-Guide) |
| Lua scripts | [Lua Scripting](Lua-Scripting) |
| Logging and diagnostics | [Diagnostics and Logging](Diagnostics-and-Logging) |
| Something is wrong | [Troubleshooting](Troubleshooting) |

## Connectors

super-uaEFI uses a 120-pin TE Superseal connector split into four plugs. Looking straight into the ECU connector face with the indexing tabs at the top, the plugs are D, A, B, C from left to right. A and B share one 60-pin housing; D and C are separate housings on either side of it.

| Plug | Pins | Harness plug (TE) | What is on it |
|---|---|---|---|
| A | 34 | [4-1437290-0](https://www.te.com/usa-en/product-4-1437290-0.html) | Sensor inputs: analog, throttle and pedal position, temperatures, Hall; +5 V sensor supplies; sensor grounds |
| B | 26 | [3-1437290-7](https://www.te.com/usa-en/product-3-1437290-7.html) | 6 ignition outputs, 8 injectors, low-side 1 to 3, flex fuel, MAP; +5 V; grounds |
| C | 34 | [4-1437290-1](https://www.te.com/usa-en/product-4-1437290-1.html) | ECU power, wideband 2, USB, EGT, low-side 4 to 6, power grounds |
| D | 26 | [3-1437290-8](https://www.te.com/usa-en/product-3-1437290-8.html) | Wideband 1, 2 H-bridges, knock, VR inputs, CAN, high-side output, switch inputs, grounds |

These are the same four harness plugs as on [rusEFI Huge](rusEFI-Huge), but on the ECU they sit in a different order and the pins carry different functions: a harness made for one board is not wired for the other.

| Pins | What is on them |
|---|---|
| 2B-7B | 6 ignition outputs |
| 8B-13B, 18B-19B | Injectors 1 to 8 |
| 20B-22B, 29C-31C | 6 low-side outputs (30C main relay) |
| 20D | High-side output |
| 4D-7D | 2 H-bridges |
| 10D-13D | 2 VR inputs |
| 8A-9A, 16A-17A, 25B, 24D-26D | Hall, flex fuel and switch inputs |
| 5A-7A, 13A-15A, 26B | Analog inputs: MAP, TPS 1 and 2, AIN 1 and 2, pedal 1 and 2 |
| 11A-12A | Coolant and intake air temperature |
| 9D | Knock |
| 27C-28C | EGT (option) |
| 1C | Ignition switch |
| 18D-19D | CAN |
| 12C-15C | USB and program button |
| 1D-3D, 8D, 15D | Wideband 1 |
| 5C-9C | Wideband 2 |
| 1A-4A, 10A, 18A-22A, 16B-17B | +5 V sensor supplies |
| 23A-34A, 23B-24B, 16D, 23D | Sensor grounds |
| 26C | +12 V battery, hot at all times |
| 10C | +12 V from the main relay, for the H-bridges |
| 2C, 11C, 18C, 22D | +12 V outputs from the main relay |
| 15B, 21C-22C, 17D | Power ground |

Pins and their functions: [interactive pinout](https://rusefi.com/docs/pinouts/super-uaefi/).

### Crimp kit

The crimp kit option on the [store page](https://www.shop.rusefi.com/shop/p/super-uaefi) has the four harness plugs and 120 terminals. A crimp tool is not included. Without the crimp kit, no harness parts are included.

![super-uaEFI crimp kit: four harness plugs and 120 terminals](Images/super-uaefi-crimp-kit.webp)

### USB

* With plastic enclosure: USB-B socket in the enclosure. Matching USB cap sold separately.
* Mini USB socket on the board
* USB is also on plug C: 12C VBUS, 13C D-, 14C D+. 15C is the program button input.

![super-uaEFI plastic enclosure with USB-B socket](Images/super-connector.webp)

### Wideband sensors

Both Bosch LSU 4.9 sensors wire to the ECU: wideband 1 to plug D, wideband 2 to plug C. Sensors are not included.

| LSU 4.9 sensor pin | Signal | Wideband 1 | Wideband 2 |
|---|---|---|---|
| 1 | Ip | [15D](https://rusefi.com/docs/pinouts/super-uaefi/?connector=26-4&pin=15D) | [7C](https://rusefi.com/docs/pinouts/super-uaefi/?connector=34-4&pin=7C) |
| 2 | Vm | [2D](https://rusefi.com/docs/pinouts/super-uaefi/?connector=26-4&pin=2D) | [8C](https://rusefi.com/docs/pinouts/super-uaefi/?connector=34-4&pin=8C) |
| 3 | Heater - | [3D](https://rusefi.com/docs/pinouts/super-uaefi/?connector=26-4&pin=3D) | [9C](https://rusefi.com/docs/pinouts/super-uaefi/?connector=34-4&pin=9C) |
| 5 | CalR | [8D](https://rusefi.com/docs/pinouts/super-uaefi/?connector=26-4&pin=8D) | [6C](https://rusefi.com/docs/pinouts/super-uaefi/?connector=34-4&pin=6C) |
| 6 | Vs (Un) | [1D](https://rusefi.com/docs/pinouts/super-uaefi/?connector=26-4&pin=1D) | [5C](https://rusefi.com/docs/pinouts/super-uaefi/?connector=34-4&pin=5C) |

Heater + (sensor pin 4) takes +12 V. The pinout suggests 18C for wideband 1 and 11C for wideband 2, both +12 V outputs from the main relay.

## Technical Details

[Schematics rev b](Hardware-files/Hellen/super-uaefi-b-schematic.pdf)

## Builds and presets

* rusEFI tuner has presets for this board under __Base Tunes__: BMW N52, Honda OBD1, Miata NA6, Miata NC, VAG i5, Small Block Chevy, GM LS gen3 and GM LS gen4, plus a Stepper IAC button
* BMW N52: adapter board and a patchcord guide for super-uaEFI, see [BMW N52](BMW-N52)
* More builds: [rusEFI builds](https://www.shop.rusefi.com/builds)

Video: super-uaEFI meets gen4 LS

[![Watch the video](https://img.youtube.com/vi/drUV_A5uE60/hqdefault.jpg)](https://www.youtube.com/watch?v=drUV_A5uE60)

## FAQ

### Buying

*__Q:__ What else do I need besides the ECU?*  
__A:__ Bosch LSU 4.9 sensors for the on-board wideband (one per channel), the mating plugs and terminals (the crimp kit option, or your own) and a crimp tool, a MAP sensor (external, or the on-board option), smart coils or on-board IGBT igniters for dumb coils, and tuning software: rusEFI tuner (free) or TunerStudio (license recommended).

*__Q:__ What is in the crimp kit?*  
__A:__ The four harness plugs and 120 terminals, see the [photo above](#crimp-kit). A crimp tool is not included.

### Engine compatibility

*__Q:__ Which engines is it for?*  
__A:__ 6 cylinders with dual throttle bodies, or 8 cylinders on wasted spark with up to 8 injectors. Looking for proper 8 cylinder sequential ignition? That's [rusEFI Huge](rusEFI-Huge). For 4-cylinder gasoline direct injection see [Power4GDI](Power4GDI).

*__Q:__ Can I use dumb coils?*  
__A:__ Yes, with on-board IGBT igniters added (many parts would work, we like ISL9V3040D3ST). Smart coils are the default.

### Hardware and features

*__Q:__ The Superseal connectors are sealed. Is the ECU waterproof?*  
__A:__ No. It comes without waterproofing considerations - please add your own potting.

*__Q:__ Can I take the SD card out?*  
__A:__ Yes, the SD card is removable. [uaEFI 121](uaefi121) has a fixed SD card.

*__Q:__ Can it control a stepper idle valve?*  
__A:__ Yes. A 4-wire stepper uses both H-bridges, so it cannot be combined with electronic throttle. See [Stepper Motor](Stepper-Motor).

*__Q:__ Does it have a second CAN bus?*  
__A:__ No. The processor pins a second CAN bus would use drive injectors 7 and 8 on this board. For two CAN buses see [rusEFI Huge](rusEFI-Huge).

## Related pages

* [uaEFI 121](uaefi121) - sibling with a 121-pin automotive header and a metal enclosure option
* [uaEFI](uaEFI) - open source hardware with the same core
* [rusEFI Huge](rusEFI-Huge) - same four Superseal plugs, up to 12 cylinders, two CAN buses
* [Superseal adapters](SUPERSEAL-adapters) - adapter boards from OEM ECU connectors to Superseal
* [TE/AMP Superseal](TE-AMP-Superseal) - Superseal plugs and headers
* [Hardware](Hardware) - all universal units
* [ECU Comparison](ECU-Comparison) - all boards side by side

🔴 [Commercial Support](https://www.shop.rusefi.com/shop/p/details-about-rusefi-ecu-technical-support) 🔴
