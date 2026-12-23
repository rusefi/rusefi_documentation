---
title: "rusEFI ECU comparison: specs side by side"
description: "rusEFI ECUs compared spec by spec: nano, uaEFI, uaEFI 121, super uaEFI, rusEFI Huge, Power4GDI. Outputs, inputs, wideband, CAN, Lua memory, connectors."
---
# rusEFI ECU Comparison

Our universal ECUs run almost the same rusEFI firmware. What differs is how much engine you can attach and what is already on the board. This page compares rusEFI ECUs side by side.

Not sure where to start? [Which rusEFI ECU do I need?](Hardware#which-rusefi-ecu-do-i-need) has quick picks. Abbreviations are spelled out in [Acronyms and Terminology](Vault-Of-Terminology).

__Jump to:__ [Which one](#which-one-do-i-need) · [Engine](#engine-capability) · [Inputs](#inputs) · [Outputs](#outputs) · [On board](#on-board) · [Physical](#physical) · [How to read this](#how-to-read-this)

## Which one do I need?

* __Up to 6 cylinders, the usual choice__: [uaEFI](uaEFI). Wideband, knock and barometric sensor on the board. [uaEFI PRO](uaEFI#uaefi-vs-uaefi-pro) has additional Lua memory and a second CAN bus.
* __1 or 2 cylinders, such as go-karts__: [nano](nano). Inductive ignition only, not CDI compatible.
* __Up to 6 cylinders with dual wideband__: [uaEFI 121](uaefi121) or [super uaEFI](super-uaEFI). Both also run a V8 on wasted spark with up to 8 injectors, for experienced users.
* __Up to 12 cylinders, fully sequential__: [rusEFI Huge](rusEFI-Huge). [Proteus](Proteus-Manual) is the legacy option.
* __4-cylinder gasoline direct injection__: [Power4GDI](Power4GDI).

## Engine capability

| | [nano](nano) | [uaEFI](uaEFI) | [uaEFI 121](uaefi121) | [super uaEFI](super-uaEFI) | [rusEFI Huge](rusEFI-Huge) | [Power4GDI](Power4GDI) | [Proteus](Proteus-Manual), legacy | [microRusEFI](microRusEFI-Manual), legacy |
|---|---|---|---|---|---|---|---|---|
| Buy | [Shop](https://www.shop.rusefi.com/shop/p/nano) | [Shop](https://www.shop.rusefi.com/shop/p/uaefi-ultra-affordable-efi) | [Shop](https://www.shop.rusefi.com/shop/p/uaefi121) | [Shop](https://www.shop.rusefi.com/shop/p/super-uaefi) | [Shop](https://www.shop.rusefi.com/shop/p/rusefi-huge) | [Shop](https://www.shop.rusefi.com/shop/p/gdi4ecu) | [Shop](https://www.shop.rusefi.com/shop/p/spring-blade-cyy7n) | [Shop](https://www.shop.rusefi.com/shop/p/microrusefi-assembled-ecu-development-module) |
| Max recommended engine | 1-2 cyl, 4 cyl batch | 1-6 cyl | 6 cyl dual throttle; 8 cyl wasted spark, experienced users | 6 cyl dual throttle; 8 cyl wasted spark, experienced users | 12 cyl | 4 cyl GDI | 12 cyl | 4 cyl |
| Injector channels | 2 | 6 sequential, up to 8 | 6 sequential, up to 8 | 8 sequential | 12 sequential, high-Z | 4 ƒ | via 16 low-side | 4 high-Z |
| Ignition channels | 2, smart or dumb coils | 6 sequential | 6, smart coils | 6, smart coils | 12, 5 V logic | 4 ƒ | 12 x 5 V | 4 x 5 V logic |
| On-board igniters (IGBT) | yes | optional | optional | optional | - | - | - | - |

## Inputs

| | nano | uaEFI | uaEFI 121 | super uaEFI | rusEFI Huge | Power4GDI | Proteus | microRusEFI |
|---|---|---|---|---|---|---|---|---|
| VR (crank / cam) | 1 | 2 | 2 | 2 | 4 | __none__ ƒ | 2 | 1, VR or Hall |
| Hall / digital | 2 digital, shared with analog | 3 | 3 | 3 | 5, plus VSS | 1 ƒ | 6 | 1 |
| Analog inputs | 5 | 9 + 2 | 7 + 2 temp | 7 + 2 temp | 13 + 4 temp | 6 ƒ | 11 + 4 temp | 10 + 4 thermistor |
| [Knock sensing](knock-sensing) | - | yes | yes | yes | dual channel | yes ƒ | yes | - |
| [Flex fuel](Flex-Fuel) input | - | yes | yes | yes | yes | - | - | - |

## Outputs

| | nano | uaEFI | uaEFI 121 | super uaEFI | rusEFI Huge | Power4GDI | Proteus | microRusEFI |
|---|---|---|---|---|---|---|---|---|
| Low-side drivers | 3, plus tach | 4 above 1 A, 6 on newer | 6 | 6 | 17 | 4 | 16 x 4 A | 2 high-current, 4 low-current |
| High-side drivers | - | - | 1 x 2 A | 1 x 2 A | 3 | - | 4 x 12 V 3 A | - |
| [Electronic throttle (DBW)](Electronic-Throttle-Body-Configuration-Guide) | - | 2 x 6 A H-bridge | 2 H-bridges | 2 H-bridges | 4 H-bridges | 1 DC output ƒ | dual | single |
| [Stepper idle valve](Stepper-Motor) | - | yes | yes | yes | yes | - ƒ | yes | yes ƒ |
| [Tachometer output](Tachometer-Output) | dedicated pin | configurable | configurable | configurable | labelled pin | configurable | configurable | configurable |

nano has a dedicated tachometer pin. rusEFI Huge has a low-side output labelled tachometer, not assigned by default. On the others, assign the tach signal to a suitable spare output. See the [Hardware FAQ](Hardware#using-your-ecu) for choosing the right kind of output for your gauge.

## On board

| | nano | uaEFI | uaEFI 121 | super uaEFI | rusEFI Huge | Power4GDI | Proteus | microRusEFI |
|---|---|---|---|---|---|---|---|---|
| [Wideband controller](rusEFI-Wideband-Controller) | - | LSU 4.9 | dual LSU 4.9 | dual LSU 4.9 | dual LSU 4.9 | LSU 4.9 | - | - |
| Barometric sensor | - | yes | yes | yes | yes | - | - | - |
| [MAP sensor](MAP-Sensor) | - | optional | optional | optional | optional | optional | - | - |
| EGT input | - | optional | optional | optional | - | - | - | - |
| SD card logging | yes | yes | yes, non-removable | yes, removable | yes | yes ƒ | yes ƒ | yes ƒ |
| [CAN bus](CAN) | 1 | up to 2 | 1 | 1 | dual | 1 ƒ | dual 1 Mbit/s ƒ | 1 ƒ |
| [Lua](Lua-Scripting) script memory, bytes | standard | standard (8000), PRO additional (48000) ƒ | standard (8000) ƒ | additional (25000) | additional (49000) ƒ | additional (26000) ƒ | additional (48000) ƒ | 10000 ƒ |
| [Bluetooth](Bluetooth) | - | optional JDY-33 | - | - | optional JDY-33 | - | - | - |

## Physical

| | nano | uaEFI | uaEFI 121 | super uaEFI | rusEFI Huge | Power4GDI | Proteus | microRusEFI |
|---|---|---|---|---|---|---|---|---|
| Connector | Superseal 26 pin | Molex Mini-Fit Jr, 68 circuits | 121-pin automotive header | Superseal 120 pin | Superseal 120 pin | Superseal 68 pin | TE Ampseal 93 pin | 48 pin |
| Enclosure | included, color varies | optional metal | optional metal | optional plastic | included | included | included | - |
| Schematics published | - | repo and gerbers | PDF | PDF | PDF and iBOM | PDF | repo | repo |
| Released | 2025 | 2023 | 2023 | 2023 | 2023 | 2024 | 2020 | 2019 |

## How to read this

* __yes__ or a number means the feature is on the board as sold.
* __optional__ means the part is not fitted by default and has to be soldered on, see the board's expansion options. In the Enclosure row it means the board is sold with or without an enclosure.
* __-__ means the board does not have it.
* __ƒ__ marks a value established from the firmware rather than from a board page, because the board page does not state it. Each one is listed below.

## Sources

The nano, uaEFI 121, super uaEFI and rusEFI Huge columns follow their board pages, which were checked against the board pinout files. Other values come from the board's own page, from [Hardware](Hardware), or from that board's configuration in the rusEFI firmware. Nothing here comes from marketing material or a third-party site.

Values marked __ƒ__ and where they came from:

| Value | Source in `rusefi/rusefi` |
|---|---|
| Power4GDI has CAN | `boards/hellen/alphax-4K-GDI/connectors/gdi-B.yaml` - pin 15B CANH, pin 16B CANL |
| microRusEFI has one CAN | `boards/microrusefi/board_configuration.cpp` - `canTxPin` set, `can2TxPin` absent |
| Proteus has two CAN | `boards/proteus/board_configuration.cpp` - `canTxPin` and `can2TxPin` both set |
| Power4GDI has no VR input | `boards/hellen/alphax-4K-GDI/connectors/gdi-B.yaml` - no reluctor pins defined |
| Power4GDI injector and ignition channels | `board_configuration.cpp` - `injectionPins[0..3]`, `ignitionPins[0..3]` |
| Power4GDI, Proteus, microRusEFI SD card | `board_configuration.cpp` - `isSdCardEnabled = true` |
| Power4GDI knock | board ships a `knock_config.h` |
| Power4GDI Hall and analog counts | that board's `connectors/*.yaml` |
| Stepper idle on microRusEFI | DC output count in `board_configuration.cpp`, applied against the rule on [Stepper Motor](Stepper-Motor) that two H-bridges drive a 4-wire stepper |
| Lua script memory | `LUA_SCRIPT_SIZE` in `controllers/generated/rusefi_generated_<bundle>.h`: uaefi 8000, uaefi_pro 48000, uaefi121 8000, alphax-8chan_f7 (rusEFI Huge) 49000, alphax-4k-gdi 26000, proteus_f7 48000, mre_f4 10000 |

rusEFI Huge tachometer pin not assigned by default: `boards/hellen/alphax-8chan/board_configuration.cpp`, the `tachOutputPin` line is commented out.

Two notes on method, so the numbers are not over-trusted:

* __`injectionPins[]` in a board config is that board's default engine setup, not its capability.__ Huge sets only four injector pins by default despite having twelve channels. Channel counts on this page therefore follow the board pages; firmware was used for counts only where the board page is silent.
* __Each source counts analog and Hall inputs differently.__ The connector files count every analog pin, including on-board MAP, knock and battery sense; the board pages count user-available inputs. Where they disagree the board page figure is shown, since that is the published specification.
