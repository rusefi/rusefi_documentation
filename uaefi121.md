---
title: "uaEFI 121: ECU with 121-pin automotive header"
description: "rusEFI ECU with a 121-pin automotive header: up to 6 cylinders sequential, dual wideband, dual electronic throttle, metal enclosure option. Pinout, FAQ."
---
# uaEFI 121

A sibling of [uaEFI](uaEFI) with an automotive 121-pin header and a metal enclosure option. [💲 Buy at the rusEFI store](https://www.shop.rusefi.com/shop/p/uaefi121)

🔴 __Community support only.__ See the [Support Statement](Support). Ask questions in the [Facebook group](https://www.facebook.com/groups/rusEfi) or on [Discord](Discord).

__New to rusEFI?__ [Start here](Home), then [rusEFI Quick Start](HOWTO-quick-start).

__Software:__ [📦 uaEFI 121 firmware (release)](https://github.com/rusefi/rusefi/releases/latest/download/rusefi_bundle_uaefi121.zip) · [🆕 rusEFI tuner for Windows (snapshot)](https://rusefi.com/installer/rusEFI_Universal_Updater.exe) · [ℹ️ Release vs Snapshot](Release-Snapshot-Latest-firmware)

![uaEFI 121](Images/121-uaefi-featured.webp)

## Specs

* [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/hellen/uaefi121/)
* One of the eight [universal units we offer](Hardware)
* TL,DR: uaEFI with a couple of extra outputs, automotive header and metal enclosure

### Ignition and injection

* 6 sequential ignition outputs, smart coils by default; on-board IGBT igniters can be added to drive legacy coils
* 8 injector outputs: six sequential injector outputs for more complex engines, up to 8 sequential injector outputs on simpler engines

### Inputs

* 2 VR inputs: one MAX9924, best for normal 12+ tooth wheels, and one discrete, best for low tooth count wheels
* 3 Hall inputs
* [Flex fuel](Flex-Fuel) input
* 4 switch inputs
* 7 analog inputs and 2 temperature inputs (coolant, intake air)
* [Knock](knock-sensing) input
* On-board digital baro sensor

### Outputs

* 2 H-bridges: dual [electronic throttle](Electronic-Throttle-Body-Configuration-Guide), [stepper idle](Idle-Control#stepper-idle-valve-wiring) or electronic wastegate
* 6 low-side outputs: 4 general purpose and 2 always-hot, relay capable, set up for main relay and fuel pump
* One 2 A high-side output

### On-board

* Dual LSU 4.9 [wideband controller](rusEFI-Wideband-Controller)
* Non-removable SD card for logging
* One [CAN bus](CAN)
* USB, see [USB](#usb)
* Standard memory for [Lua scripts](Lua-Scripting); for larger scripts see [super-uaEFI](super-uaEFI)

### Physical

* 121-pin automotive header (40P + 81P), see [Connectors](#connectors)
* Metal enclosure option, see [Models](#models)
* Comes WITHOUT waterproofing considerations - please add your own potting!

free open source firmware - support us at <https://www.patreon.com/rusefi>

## Models

The store sells two models.

| | Naked PCB | With metal enclosure |
|---|---|---|
| Enclosure | none | off-the-shelf cast aluminum enclosure |
| USB | mini USB socket on the board | USB-B socket |

![uaEFI 121 naked PCB](Images/121-pcb.webp)

![uaEFI 121 with metal enclosure](Images/121-metal-enclosure.webp)

## Expansion options

These are not fitted on a standard unit.

| Expansion | What it does |
|---|---|
| On-board IGBT igniters | Drive legacy (dumb) coils |
| On-board [MAP sensor](on-board-MAP) | Manifold pressure without an external sensor |
| On-board EGT | Exhaust gas temperature input on pins 21 and 22 |
| [Bluetooth](Bluetooth) | Optional JDY-33 module |

## uaEFI 121 User Documentation

uaEFI 121 is a sibling of uaEFI, so much of the [uaEFI](uaEFI) page applies. New to rusEFI? Start with the [Getting Started roadmap](Getting-Started), which walks through the whole path from choosing hardware to a first start.

| Topic | Page |
|---|---|
| Wiring and connections | [Wiring & Connectivity Overview](FAQ-Basic-Wiring-and-Connections) |
| Firmware install and updates | [HOWTO Update Firmware](HOWTO-Update-Firmware), [Release vs Snapshot](Release-Snapshot-Latest-firmware) |
| Trigger setup | [Trigger Configuration Guide](Trigger-Configuration-Guide) |
| On-board wideband | [rusEFI Wideband Controller](rusEFI-Wideband-Controller) |
| Idle control | [Idle Control](Idle-Control), [Stepper Motor](Stepper-Motor) |
| Electronic throttle | [Electronic Throttle Body Configuration Guide](Electronic-Throttle-Body-Configuration-Guide) |
| Wireless connection | [Bluetooth](Bluetooth) |
| Logging and diagnostics | [Diagnostics and Logging](Diagnostics-and-Logging) |
| Something is wrong | [Troubleshooting](Troubleshooting) |

## Connectors

One 121-pin automotive header made of two sections, 40 + 81 pins. It ships with the TE 1241434-1 header, the "German" style used on Audi, VW and Mini. The "Asian" style used on Kia and Hyundai looks almost the same but does not mate with it, see [OEM 121 pin connectors](OEM-121-pin-connectors). Pins 1 to 81 are in the 81-pin section, pins 82 to 121 in the 40-pin section.

| Part | Part numbers |
|---|---|
| 81-pin plug | 1355171-1 (housing), 368389-1 (cover), 368382-1 (retainer); VW part number 1J0906385C |
| 40-pin plug | 0-1355172-1, 038906379B |
| Terminals | 928886-1 |

| Pins | What is on them |
|---|---|
| 1-2, 4-5 | 2 H-bridges |
| 8-13 and 27-32 | 6 ignition outputs; each output is on two pins |
| 14-16, 86-88 | 6 low-side outputs (86 main relay, 87 fuel pump) |
| 17-20 | 2 VR inputs |
| 21-22 | EGT (option) |
| 33-36, 42, 84, 85, 89 | Hall, flex fuel and switch inputs |
| 37-41, 90-91 | Analog inputs: MAP, TPS 1 and 2, AIN 1 and 2, pedal 1 and 2 |
| 43 | High-side output |
| 44-51 | Injectors 1 to 8 |
| 63, 65 | Intake air and coolant temperature |
| 81 | Knock |
| 82-83 | CAN |
| 94-97, 102-105, 117-119, 121 | Both wideband sensors |
| 108 | Ignition switch |
| 109-113 | Program button and USB |
| 52-62, 64, 66, 68, 98-99 | Sensor grounds |
| 71-80, 106-107 | +5 V sensor supplies |
| 3, 23-24, 114-116, 120 | Power and ground |

Every pin, with its function: [interactive pinout](https://rusefi.com/docs/pinouts/hellen/uaefi121/).

### Crimp kit

The store sells a crimp kit option. The mating harness is not included otherwise.

![uaEFI 121 crimp kit](Images/121-crimp-kit-out.webp)

### USB

* With metal enclosure: USB-B socket. The matching cap CAP-WADMLPC2 is sold separately.
* Naked PCB: no USB-B socket (UB-20PMFP-LC7002); there is a mini USB socket on the board.
* USB is also on the connector: 110 VBUS, 111 D-, 112 D+, 113 GND.

### Wideband sensors

Both Bosch LSU 4.9 sensors wire to the 121-pin connector. Sensors are not included.

| LSU 4.9 sensor pin | Signal | Wideband 1 | Wideband 2 |
|---|---|---|---|
| 1 | Ip | 103 | 95 |
| 2 | Vm | 104 | 96 |
| 3 | Heater - | 119 | 121 |
| 4 | Heater + | 117 | 118 |
| 5 | CalR | 102 | 94 |
| 6 | Vs (Un) | 105 | 97 |

## Technical Details

[Schematics rev B](Hardware-files/Hellen/uaefi121-b-schematic.pdf)

[uaEFI 121 interactive BOM rev B](https://rusefi.com/docs/ibom/uaefi121-b-ibom.html)

## Presets

rusEFI tuner has presets for this board under __Base Tunes__: Small Block Chevy, GM LS gen4 and VAG i5, plus a Stepper IAC button.

## FAQ

### Buying

*__Q:__ What else do I need besides the ECU?*  
__A:__ Bosch LSU 4.9 sensors for the on-board wideband (one per channel), the mating plugs and terminals (the crimp kit option, or your own), smart coils or on-board IGBT igniters for dumb coils, and tuning software: rusEFI tuner (free) or TunerStudio (license recommended).

*__Q:__ Does naked come with USB-B?*  
__A:__ No, naked comes without UB-20PMFP-LC7002. It has a mini USB socket on the board.

*__Q:__ Is the USB cap included?*  
__A:__ No, the matching cap CAP-WADMLPC2 is sold separately.

*__Q:__ Are there going to be gerbers and bom list etc. available for uaefi121?*  
__A:__ There are no plans to make this unit open source hardware at the moment. Same for the mega-uaefi hellen module.

### Engine compatibility

*__Q:__ Which engines is it for?*  
__A:__ 6 cylinders with dual throttle bodies, or 8 cylinders on wasted spark with up to 8 injectors. Looking for proper 8 cylinder sequential ignition? That's [rusEFI Huge](rusEFI-Huge). For 4-cylinder gasoline direct injection see [Power4GDI](Power4GDI).

*__Q:__ Can I use dumb coils?*  
__A:__ Yes, with on-board IGBT igniters added. Smart coils are the default.

*__Q:__ Which style of 121-pin connector does it use?*  
__A:__ It ships with 1241434-1 header; see also [OEM 121 pin connectors](OEM-121-pin-connectors).

### Hardware and features

*__Q:__ Is the metal enclosure waterproof?*  
__A:__ No. It comes without waterproofing considerations - please add your own potting.

*__Q:__ Can I take the SD card out?*  
__A:__ No, the SD card is on the board and non-removable. [super-uaEFI](super-uaEFI) has a removable SD card option.

*__Q:__ Can it control a stepper idle valve?*  
__A:__ Yes. A 4-wire stepper uses two H-bridges, and this board has two. See [Stepper Motor](Stepper-Motor).

*__Q:__ I have questions*  
__A:__ Part of the context is the fact that uaefi121 is a sibling of the fully open-source <https://github.com/rusefi/uaefi/> so much of [uaEFI](uaEFI) applies.

## Changelog

### rev E

* TC2030 jtag pads added

### rev D

* on-board logging

### rev B

* pin 108 ignition key added
* silkscreen improvements

### rev A

it's alive!

## Related pages

* [uaEFI](uaEFI) - the parent board
* [super-uaEFI](super-uaEFI) - sibling with STM32F7 for larger Lua scripts and motorsport Superseal headers
* [rusEFI Huge](rusEFI-Huge) - proper 8-cylinder sequential ignition
* [Hardware](Hardware) - all eight universal units
* [ECU Comparison](ECU-Comparison) - all boards side by side
* [OEM 121 pin connectors](OEM-121-pin-connectors) - the two 121-pin connector styles

🔴 [Commercial Support](https://www.shop.rusefi.com/shop/p/details-about-rusefi-ecu-technical-support) 🔴
