---
title: "rusEFI Huge: ECU for up to 12 cylinders"
description: "rusEFI ECU for up to 12 cylinders, sequential fuel and spark: dual wideband, 4 H-bridges, dual CAN, 120-pin Superseal. Specs, connectors, pinout, FAQ."
---
# rusEFI Huge

Our most powerful ECU: up to 12 cylinders with dual wideband. [💲 Buy at the rusEFI store](https://www.shop.rusefi.com/shop/p/rusefi-huge)

🔴 __Community support only.__ See the [Support Statement](Support). Ask questions in the [Facebook group](https://www.facebook.com/groups/rusEfi) or on [Discord](Discord).

__New to rusEFI?__ [Start here](Home), then [rusEFI Quick Start](HOWTO-quick-start).

__Software:__ [📦 Huge firmware (release)](https://github.com/rusefi/rusefi/releases/latest/download/rusefi_bundle_alphax-8chan_f7.zip) · [🆕 rusEFI tuner for Windows (snapshot)](https://rusefi.com/installer/rusEFI_Universal_Updater.exe) · [ℹ️ Release vs Snapshot](Release-Snapshot-Latest-firmware)

![rusEFI Huge in its enclosure](Images/huge-rusefi.webp)

## Specs

* [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/hellen/alphax-platinum/)
* One of the eight [universal units we offer](Hardware)

### Ignition and injection

* 12 sequential injector outputs for high-impedance injectors
* 12 sequential ignition outputs, 5 V logic for smart coils
* No on-board igniters: dumb coils need external igniters

### Inputs

* 4 VR inputs: one MAX9924 (VR1, can also take a Hall sensor) and three discrete (VR2 to VR4)
* 5 Hall inputs, plus a vehicle speed (VSS) Hall input
* VR3 and Hall 2 cannot be used at the same time
* 13 analog inputs
* 4 temperature inputs: 2 base (coolant, intake air) and 2 auxiliary
* 4 switch inputs
* [Flex fuel](Flex-Fuel) input
* Dual channel [knock](knock-sensing) input
* On-board digital baro sensor

### Outputs

* 4 H-bridges: dual [electronic throttle](Electronic-Throttle-Body-Configuration-Guide), [stepper idle](Idle-Control#stepper-idle-valve-wiring) or electronic wastegate
* 17 low-side outputs: 7 general purpose, 4 VVT, and outputs labelled fuel pump, fan, main relay, nitrous, tachometer and boost
* 3 high-side outputs

### On-board

* Dual LSU 4.9 [wideband controller](rusEFI-Wideband-Controller)
* SD card logging
* Dual [CAN bus](CAN)
* USB-B socket in the enclosure lid
* Extra memory for [Lua scripts](Lua-Scripting)

### Physical

* Ships assembled in an enclosure
* 120-pin Superseal connector, four plugs, see [Connectors](#connectors)

## Expansion options

| Expansion | What is needed |
|---|---|
| On-board MAP sensor | Not fitted: solder-on MPXH6400A, or the legacy MPX4250AP, see [on-board MAP](on-board-MAP) |
| On-board [Bluetooth](Bluetooth) | Optional JDY-33 module, see the [FAQ](#hardware-and-features) |

## Huge User Documentation

New to rusEFI? Start with the [Getting Started roadmap](Getting-Started), which walks through the whole path from choosing hardware to a first start.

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

Huge uses a 120-pin TE Superseal connector split into four plugs. Looking straight into the ECU connector face with the locking tabs at the top, the plugs are A, B, C, D from left to right. On the board, A and B share one 60-pin housing.

| Plug | Pins | Harness plug (TE) | What is on it |
|---|---|---|---|
| A | 34 | [4-1437290-0](https://www.te.com/usa-en/product-4-1437290-0.html) | Sensor inputs: analog, throttle and pedal position, temperatures, Hall, VSS, flex fuel, switches; +5 V sensor supply; sensor and power grounds |
| B | 26 | [3-1437290-7](https://www.te.com/usa-en/product-3-1437290-7.html) | VR inputs, both wideband sensors, knock; ECU power (+12 V run/start, +12 V from main relay for the H-bridges); regulated +12 V output; +5 V; grounds |
| C | 34 | [4-1437290-1](https://www.te.com/usa-en/product-4-1437290-1.html) | 12 ignition outputs, 4 H-bridges, 3 high-side, low-side 3 to 7, both CAN buses, grounds |
| D | 26 | [3-1437290-8](https://www.te.com/usa-en/product-3-1437290-8.html) | 12 injectors, VVT 1 to 4, fuel pump, fan, main relay, nitrous, tachometer, boost, low-side 1 and 2, grounds |

Every pin, with its function: [interactive pinout](https://rusefi.com/docs/pinouts/hellen/alphax-platinum/).

### Crimp kit

The crimp kit option on the [store page](https://www.shop.rusefi.com/shop/p/rusefi-huge) has the four harness plugs and a bag of terminals. A crimp tool is not included.

![rusEFI Huge crimp kit: four harness plugs and terminals](Images/huge-with-crimp-kit-120.webp)

### Wideband sensors

Both Bosch LSU 4.9 sensors wire to plug B, except heater + (sensor pin 4). Sensors are not included.

Heater + does not go through the ECU: wire it to +12 V from the main relay.

| LSU 4.9 sensor pin | Signal | Wideband 1 | Wideband 2 |
|---|---|---|---|
| 1 | Ip | 16B | 10B |
| 2 | Vm | 15B | 9B |
| 3 | Heater - | 14B | 8B |
| 4 | Heater + | +12 V from the main relay | +12 V from the main relay |
| 5 | CalR | 17B | 11B |
| 6 | Vs (Un) | 18B | 12B |

## Technical Details

[Schematics rev C](https://github.com/rusefi/rusefi_documentation/raw/master/Hardware-files/Hellen/alphax_8ch-c-schematic.pdf)

[iBom rev C](https://rusefi.com/docs/ibom/alphax_8ch-c-ibom.html)

## Builds and presets

* [Pontiac GTO endurance race car](https://rusefi.com/forum/viewtopic.php?t=3180): GM 5.3 V8, 8 injectors and 8 coils sequential, electronic throttle, and a Lua script talking over CAN to a ZF 8HP gearbox controller. [Tune on rusEFI Online](https://rusefi.com/online/view.php?msq=1815)
* More builds: [rusEFI builds](https://www.shop.rusefi.com/builds)
* rusEFI tuner has presets for this board under __Base Tunes__: Small Block Chevy, GM Gen4 and Gen5 small block, and GM LCV 2.5, LNF 2.0T and LTG 2.0T

## FAQ

### Buying

*__Q:__ What else do I need besides the ECU?*  
__A:__ Bosch LSU 4.9 sensors for the on-board wideband (one per channel), a harness (the crimp kit, or your own plugs and terminals, plus a crimp tool), a MAP sensor (solder-on or external), smart coils or external igniters, and tuning software: rusEFI tuner (free) or TunerStudio (license recommended).

*__Q:__ What is in the crimp kit?*  
__A:__ The four harness plugs and a bag of terminals, see the [photo above](#crimp-kit). A crimp tool is not included.

### Engine compatibility

*__Q:__ Which engines is it for?*  
__A:__ Engines up to 12 cylinders with sequential fuel and spark, such as V8, V10 and V12. A V8 runs fully sequential: 8 injectors and 8 coils, see the [GTO build](#builds-and-presets). For up to 6 cylinders see [uaEFI](uaEFI); for 4-cylinder gasoline direct injection see [Power4GDI](Power4GDI).

*__Q:__ Can I use dumb coils?*  
__A:__ Not directly. The ignition outputs are 5 V logic for smart coils and there are no on-board igniters, so dumb coils need external igniters.

*__Q:__ Can I use low-impedance injectors?*  
__A:__ The injector outputs are for high-impedance injectors.

### Hardware and features

*__Q:__ How do I add Bluetooth?*  
__A:__ With the optional JDY-33 module fitted, run this in rusEFI tuner:

```text
bluetooth_jdy 115200 huge 1234
```

This sets the module to 115200 baud, names it `huge` and sets the PIN to `1234`. The command waits until the serial channel is quiet, so close the tuner session and keep the board powered. When it finishes, power-cycle the ECU. Details: [Bluetooth](Bluetooth).

*__Q:__ Can I use VR3 and Hall 2 at the same time?*  
__A:__ No, use one or the other.

*__Q:__ Can it control a stepper idle valve?*  
__A:__ Yes. A 4-wire stepper uses two of the four H-bridges. See [Stepper Motor](Stepper-Motor) and [Stepper idle valve wiring](Idle-Control#stepper-idle-valve-wiring).

## Changelog

### rev D2

* improved USB silkscreen

### rev D

* WBO CANbus flipped fix

### rev C

general availability!

### rev A

Early prototype - it was even larger!

<img width="845" alt="rusEFI Huge rev A prototype" src="https://github.com/user-attachments/assets/7acf20e7-8e15-463b-a17a-af9a5c3951f8" />

## Related pages

* [Hardware](Hardware) - all eight universal units
* [ECU Comparison](ECU-Comparison) - all boards side by side
* [super-uaEFI](super-uaEFI) - smaller sibling with the same 120-pin Superseal plugs
* [Power4GDI](Power4GDI) - 4-cylinder gasoline direct injection
* [Proteus](Proteus-Manual) - older 12-cylinder unit

🔴 [Commercial Support](https://www.shop.rusefi.com/shop/p/details-about-rusefi-ecu-technical-support) 🔴
