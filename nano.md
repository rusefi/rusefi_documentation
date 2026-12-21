---
title: "rusEFI nano: ECU for 1 and 2 cylinder engines"
description: "Small rusEFI ECU for 1 and 2 cylinder engines, such as go-karts. Smart or dumb coils, VR input, 26-pin Superseal. Specs, pinout, FAQ."
---
# rusEFI nano

Our smallest universal ECU, for one and two cylinder engines such as go-karts. [💲 Buy at the rusEFI store](https://www.shop.rusefi.com/shop/p/nano)

🔴 __Community support only.__ See the [Support Statement](Support). Ask questions in the [Facebook group](https://www.facebook.com/groups/rusEfi) or on [Discord](Discord).

__New to rusEFI?__ [Start here](Home), then [rusEFI Quick Start](HOWTO-quick-start).

__Software:__ [📦 nano firmware (release)](https://github.com/rusefi/rusefi/releases/latest/download/rusefi_bundle_nano.zip) · [🆕 rusEFI tuner for Windows (snapshot)](https://rusefi.com/installer/rusEFI_Universal_Updater.exe) · [ℹ️ Release vs Snapshot](Release-Snapshot-Latest-firmware)

![rusEFI nano](Images/nano-featured.webp)

## Specs

* [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/nano/)
* One of the eight [universal units we offer](Hardware)
* 🔴 DESIGNED FOR INDUCTIVE IGNITION 🔴
* 🔴 NOT COMPATIBLE WITH CDI 🔴

### Ignition and injection

* 2 ignition channels, smart or dumb coils: each channel has one pin for a smart coil and one pin for a dumb coil, driven by an on-board IGBT
* 2 injector outputs: one or two cylinders sequential, or 4 cylinders in batch mode with most high-impedance injectors

### Inputs

* 1 VR crank input
* 5 analog inputs: throttle position, MAP, coolant temperature, O2 and one auxiliary
* The MAP and coolant pins can be used as digital inputs instead
* No dedicated intake air temperature pin, see the [FAQ](#engine-compatibility)

### Outputs

* Low-side outputs for the fuel pump relay, the idle valve and one general purpose
* Dedicated [tachometer output](Tachometer-Output)

### On-board

* SD card logging
* One [CAN bus](CAN)
* USB-C for online tuning
* Standard memory for [Lua scripts](Lua-Scripting); for larger scripts see [super-uaEFI](super-uaEFI)

### Physical

* One 26-pin Superseal connector, see [Connectors](#connectors)
* Ships in an enclosure, color varies

Not on this board: wideband controller, knock input, on-board MAP and baro sensors, electronic throttle, stepper idle, flex fuel input. For these, see [uaEFI](uaEFI).

## nano User Documentation

New to rusEFI? Start with the [Getting Started roadmap](Getting-Started), which walks through the whole path from choosing hardware to a first start.

| Topic | Page |
|---|---|
| Wiring and connections | [Wiring & Connectivity Overview](FAQ-Basic-Wiring-and-Connections) |
| Firmware install and updates | [HOWTO Update Firmware](HOWTO-Update-Firmware), [Release vs Snapshot](Release-Snapshot-Latest-firmware) |
| Trigger setup | [Trigger Configuration Guide](Trigger-Configuration-Guide) |
| Ignition | [Ignition](Ignition) |
| Idle control | [Idle Control](Idle-Control) |
| Tachometer | [Tachometer Output](Tachometer-Output) |
| Logging and diagnostics | [Diagnostics and Logging](Diagnostics-and-Logging) |
| Something is wrong | [Troubleshooting](Troubleshooting) |

## Connectors

One 26-pin [TE Superseal](TE-AMP-Superseal) connector, pins 1D to 26D. Pins and their functions: [interactive pinout](https://rusefi.com/docs/pinouts/nano/).

### Inputs and outputs

Pin numbers link to the interactive pinout.

| Outputs | Pins |
|---|---|
| Ignition 1 and 2, dumb coils (on-board IGBT) | [1D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=1D), [20D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=20D) |
| Ignition 1 and 2, smart coils | [15D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=15D), [21D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=21D) |
| Injectors 1 and 2 | [26D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=26D), [24D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=24D) |
| Fuel pump relay | [19D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=19D) |
| Idle valve | [13D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=13D) |
| General purpose low-side | [25D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=25D) |
| Tachometer | [7D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=7D) |

| Inputs | Pins |
|---|---|
| VR crank sensor + and - | [14D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=14D), [8D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=8D) |
| Throttle position | [10D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=10D) |
| MAP, or digital input | [4D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=4D) |
| Coolant temperature, or digital input with pull-up | [3D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=3D) |
| O2 | [11D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=11D) |
| Auxiliary analog | [23D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=23D) |

| Power and CAN | Pins |
|---|---|
| 12 V battery | [6D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=6D) |
| Power ground | [16D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=16D), [22D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=22D) |
| +5 V sensor supply | [2D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=2D), [9D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=9D) |
| Sensor ground | [5D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=5D), [12D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=12D) |
| CAN low, CAN high | [17D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=17D), [18D](https://rusefi.com/docs/pinouts/nano/?connector=26-4&pin=18D) |

### Wiring options

The harness is not included. The store sells two options: a crimp kit, or a crimped wires kit with the wires already crimped, so no crimp tool is needed.

![nano crimp kit: plug and loose terminals](Images/nano-crimp-kit.webp)

![nano crimped wires kit: plug and wires with crimped terminals](Images/nano-crimp-wires-kit.webp)

## Builds and presets

* Opel Ascona 2.4 on Weber carburetors: nano runs the ignition only, replacing the distributor, with a rev limiter and an ignition map matched to the cam. For professional builders, not a first rusEFI car. [Tune on rusEFI Online](https://rusefi.com/online/view.php?msq=1812)
* More builds: [rusEFI builds](https://www.shop.rusefi.com/builds)
* rusEFI tuner has no presets for this board under __Base Tunes__ in the current release.

## FAQ

### Buying

*__Q:__ What else do I need besides the ECU?*  
__A:__ A harness (one of the wiring options, or your own plug, terminals and crimp tool), sensors, coils, injectors, and tuning software: rusEFI tuner (free) or TunerStudio (license recommended).

*__Q:__ Does it come with an enclosure?*  
__A:__ Yes, the color varies.

![nano enclosures in four colors](Images/nano-colors.webp)

*__Q:__ Is nano the same as the Purple Gateway?*  
__A:__ No. The [Purple Gateway](purple-gateway) looks similar but is a totally different device, a transmission gateway, not an engine ECU.

*__Q:__ where is the source code?!*  
__A:__ [It's-complicated](It's-complicated)

### Engine compatibility

*__Q:__ Which engines is it for?*  
__A:__ One or two cylinder engines, or a 4 cylinder in batch mode with most high-impedance injectors. It can also run the ignition only, see the [Ascona build](#builds-and-presets). For more cylinders see [uaEFI](uaEFI).

*__Q:__ Does it work with CDI ignition?*  
__A:__ No. nano is designed for inductive ignition and is not compatible with CDI.

*__Q:__ Does the VR input work with a single tooth trigger?*  
__A:__ No. Use a trigger wheel with 12 or more teeth, see the [Trigger Configuration Guide](Trigger-Configuration-Guide).

*__Q:__ What about intake air temperature?*  
__A:__ this board does not have a dedicated IAT pin, you would have to re-purpose any of the unused analog inputs with a 4.7K pull-up to 5v.

### Hardware and features

*__Q:__ Can I use dumb coils?*  
__A:__ Yes. Each ignition channel has a pin for dumb coils with an on-board IGBT (1D, 20D) and a pin for smart coils (15D, 21D).

*__Q:__ Can it control an electronic throttle or a stepper idle valve?*  
__A:__ No, there is no H-bridge on this board. For those see [uaEFI](uaEFI).

## Related pages

* [uaEFI](uaEFI) - up to 6 cylinders, with on-board wideband, knock and electronic throttle
* [Purple Gateway](purple-gateway) - looks similar, but it is a transmission gateway
* [Hardware](Hardware) - all eight universal units
* [ECU Comparison](ECU-Comparison) - all boards side by side
* [TE/AMP Superseal](TE-AMP-Superseal) - Superseal connector part numbers

🔴 [Commercial Support](https://www.shop.rusefi.com/shop/p/details-about-rusefi-ecu-technical-support) 🔴
