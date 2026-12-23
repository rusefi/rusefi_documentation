---
title: "rusEFI ECUs: choose a board for your engine"
description: "rusEFI ECUs for 1 to 12 cylinder engines: nano, uaEFI, uaEFI 121, super uaEFI, rusEFI Huge, Power4GDI. Which one to pick and what else you need."
---
# rusEFI Hardware

Our universal ECUs run almost the same rusEFI firmware and differ in how much engine they drive and what is on the board. See also our [Mission Statement](Mission-Statement).

[💲 Buy at the rusEFI store](https://www.shop.rusefi.com/shop) or the [rusEFI eBay store](https://www.ebay.com/str/rusefi)

🔴 __Community support only.__ See the [Support Statement](Support). Ask questions in the [Facebook group](https://www.facebook.com/groups/rusEfi) or on [Discord](Discord).

__New to rusEFI?__ [Start here](Home), then [rusEFI Quick Start](HOWTO-quick-start). Tuning an engine for the first time? Work with an experienced tuner.

__On this page:__ [Current ECUs](#current-ecus) · [Which ECU do I need?](#which-rusefi-ecu-do-i-need) · [Quick picks](#quick-picks) · [What else you need](#what-else-you-need) · [Plug-and-play](#plug-and-play-ecus) · [Legacy](#legacy-ecus) · [More hardware](#more-rusefi-hardware) · [FAQ](#faq) · Spec by spec: [ECU Comparison](ECU-Comparison)

## Current ECUs

| ECU | Engines | On the board | Connector and case | Buy |
|---|---|---|---|---|
| [nano](nano) | 1 or 2 cylinders, such as go-karts | Smart or dumb coils, VR crank input, SD logging, CAN | Superseal 26 pin, enclosure included | [Shop](https://www.shop.rusefi.com/shop/p/nano) |
| [uaEFI](uaEFI) | Up to 6 cylinders | Wideband, knock, baro sensor, 2 H-bridges. PRO: additional Lua memory, second CAN bus | Molex Mini-Fit Jr, metal enclosure option | [Shop](https://www.shop.rusefi.com/shop/p/uaefi-ultra-affordable-efi) |
| [uaEFI 121](uaefi121) | Up to 6 cylinders; V8 on wasted spark for experienced users | Dual wideband, knock, baro sensor, 2 H-bridges, 8 injector outputs | 121-pin automotive header, metal enclosure option | [Shop](https://www.shop.rusefi.com/shop/p/uaefi121) |
| [super uaEFI](super-uaEFI) | Up to 6 cylinders; V8 on wasted spark for experienced users | As uaEFI 121, plus additional Lua memory and a removable SD card | Superseal 120 pin, plastic enclosure option | [Shop](https://www.shop.rusefi.com/shop/p/super-uaefi) |
| [uaBrain](uaBrain) | Up to 6 cylinders | Solder-down module for your own carrier board: dual wideband, dual knock, 2 H-bridges, dual CAN, dual EGT, Wi-Fi | Castellated edge connectors, soldered to your carrier board | [Shop](https://www.shop.rusefi.com/shop/p/uabrain) |
| [rusEFI Huge](rusEFI-Huge) | Up to 12 cylinders, fully sequential | Dual wideband, dual knock, 4 H-bridges, dual CAN, additional Lua memory | Superseal 120 pin, enclosure included | [Shop](https://www.shop.rusefi.com/shop/p/rusefi-huge) |
| [Power4GDI](Power4GDI) | 4 cylinders, gasoline direct injection | Wideband. Check the pinout against your engine first | Superseal 68 pin | [Shop](https://www.shop.rusefi.com/shop/p/gdi4ecu) |

## Which rusEFI ECU do I need?

Your choice depends on cylinder number and complexity of your build.

<div class="board-map">
<p class="bm-note"><span class="bm-desk">On this diagram higher rows suit more complex projects.</span><span class="bm-mob">From the simplest project to the most complex.</span></p>
<div class="bm-plot" role="group" aria-label="rusEFI boards by number of cylinders and project complexity">
<div class="bm-y" aria-hidden="true"><span>High</span><span class="bm-line"></span><span class="bm-lbl">Project complexity</span><span>Low</span></div>
<span class="bm-col c1" aria-hidden="true"></span>
<span class="bm-col c2" aria-hidden="true"></span>
<span class="bm-col c4" aria-hidden="true"></span>
<span class="bm-col c6" aria-hidden="true"></span>
<span class="bm-col c8" aria-hidden="true"></span>
<span class="bm-col c12" aria-hidden="true"></span>
<div class="bm-tier" aria-hidden="true"><span>Same complexity tier</span></div>
<a class="bm-card k-large p-huge" href="rusEFI-Huge"><img src="Images/huge-rusefi.webp" alt="" width="64" height="48" loading="lazy"><span class="bm-txt"><span class="bm-name">rusEFI Huge<span class="bm-cyl">4-12 cyl</span></span><span class="bm-desc">8 to 12 cylinders, or fewer with many actuators. 12 injector and 12 coil outputs, 4 H-bridges, dual wideband, dual knock, dual CAN.</span></span></a>
<a class="bm-card k-diy p-brain" href="uaBrain"><img src="Images/uabrain-pcb.webp" alt="" width="64" height="48" loading="lazy"><span class="bm-txt"><span class="bm-name">uaBrain<span class="bm-cyl">4-6 cyl</span></span><span class="bm-desc">Solder-down module for your own carrier board. Dual wideband, dual EGT, Wi-Fi.</span></span></a>
<a class="bm-card k-ua p-super" href="super-uaEFI"><img src="Images/super-uaefi-featured.webp" alt="" width="64" height="48" loading="lazy"><span class="bm-txt"><span class="bm-name">super uaEFI<span class="bm-cyl">4-6 cyl</span></span><span class="bm-desc">Superseal 120 pin plugs, the same as rusEFI Huge. Dual wideband, additional Lua memory.</span></span></a>
<a class="bm-card k-ua p-121" href="uaefi121"><img src="Images/121-uaefi-featured.webp" alt="" width="64" height="48" loading="lazy"><span class="bm-txt"><span class="bm-name">uaEFI 121<span class="bm-cyl">4-6 cyl</span></span><span class="bm-desc">One 121-pin automotive plug, dual wideband, metal enclosure option.</span></span></a>
<a class="bm-card k-ua p-uaefi" href="uaEFI"><img src="Images/uaefi-thumb.webp" alt="" width="64" height="48" loading="lazy"><span class="bm-txt"><span class="bm-name">uaEFI / uaEFI PRO<span class="bm-cyl">1-6 cyl</span></span><span class="bm-desc">The usual choice: wideband, knock, baro and dual electronic throttle on the board. PRO adds additional Lua memory, a second CAN bus and a knock spectrogram.</span></span></a>
<a class="bm-card k-small p-nano" href="nano"><img src="Images/nano-featured.webp" alt="" width="64" height="48" loading="lazy"><span class="bm-txt"><span class="bm-name">nano<span class="bm-cyl">1-2 cyl</span></span><span class="bm-desc">Smallest ECU, for go-karts. SD logging, CAN. No wideband, no knock. Inductive ignition only, not CDI.</span></span></a>
<span class="bm-x c1" aria-hidden="true">1</span>
<span class="bm-x c2" aria-hidden="true">2</span>
<span class="bm-x c4" aria-hidden="true">4</span>
<span class="bm-x c6" aria-hidden="true">6</span>
<span class="bm-x c8" aria-hidden="true">8</span>
<span class="bm-x c12" aria-hidden="true">12</span>
</div>
<div class="bm-xtitle" aria-hidden="true">Number of cylinders</div>
</div>

Not on the chart: [Power4GDI](Power4GDI) for 4-cylinder direct injection, [plug-and-play ECUs](#plug-and-play-ecus) and the [legacy ECUs](#legacy-ecus).

### Quick picks

| You want                                                                                              | Look at                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A port-injected engine up to 6 cylinders                                                              | [uaEFI](uaEFI), the usual choice                                                                                                                         |
| A go-kart or another 1 or 2 cylinder engine                                                           | [nano](nano)                                                                                                                                             |
| 1 or 2 cylinders with wideband, knock or electronic throttle                                          | [uaEFI](uaEFI); nano has none of these                                                                                                                   |
| A V6 with a wideband sensor on each bank                                                              | [uaEFI 121](uaefi121) or [super uaEFI](super-uaEFI): dual wideband on the board. V8 and up: [rusEFI Huge](rusEFI-Huge)                                   |
| A metal case                                                                                          | [uaEFI](uaEFI) or [uaEFI 121](uaefi121), metal enclosure option                                                                                          |
| The same Superseal plugs as rusEFI Huge                                                               | [super uaEFI](super-uaEFI)                                                                                                                               |
| Large [Lua scripts](Lua-Scripting)                                                                    | [uaEFI PRO](uaEFI#uaefi-vs-uaefi-pro), [super uaEFI](super-uaEFI) or [rusEFI Huge](rusEFI-Huge): additional [Lua script memory](ECU-Comparison#on-board) |
| A second [CAN bus](CAN)                                                                               | [uaEFI PRO](uaEFI#uaefi-vs-uaefi-pro) or [rusEFI Huge](rusEFI-Huge)                                                                                      |
| A fully sequential V8, or a V10 or V12                                                                | [rusEFI Huge](rusEFI-Huge)                                                                                                                               |
| Two [electronic throttles](Electronic-Throttle-Body-Configuration-Guide) plus an electronic wastegate | [rusEFI Huge](rusEFI-Huge): 4 H-bridges. uaEFI boards have 2                                                                                             |
| Dumb (legacy) coils                                                                                   | [nano](nano) drives them. uaEFI boards: on-board igniter option. rusEFI Huge: external igniters                                                          |
| 4-cylinder gasoline direct injection                                                                  | [Power4GDI](Power4GDI)                                                                                                                                   |
| Your own carrier or adapter board                                                                     | [uaBrain](uaBrain)                                                                                                                                       |
| Keep the factory harness                                                                              | [Plug-and-play ECUs](#plug-and-play-ecus)                                                                                                                |

Still not sure? Look up your engine in [Vehicles and Engines](Vehicles-and-Engines), or post it in the [Facebook group](https://www.facebook.com/groups/rusEfi) or on [Discord](Discord) before you order.

## What else you need

Each board page answers this in its FAQ. In short:

* Bosch LSU 4.9 wideband sensors, one per on-board wideband channel
* A harness: the crimp kit option, or your own plugs, terminals and a crimp tool
* A MAP sensor: external, or the on-board option
* Smart coils, or igniters for dumb coils, see [Quick picks](#quick-picks)
* Sensors and injectors for your engine
* Tuning software: rusEFI tuner (free) or TunerStudio (license recommended)
* A starting tune: [Does This Come With a Base Map?](Basemap)

## Plug-and-play ECUs

These plug into the factory harness of a specific car.

* [Honda OBD1](uaEFI-Honda-OBD1): uaEFI for Honda OBD1
* [GM E38](GM-E38): standalone compatible with the GM E38 pinout
* [GM E92](PnP-E92): prototype, read its page first
* Make one for your car: [Hellen One Platform](Hellen-One-Platform)

## Legacy ECUs

Older designs, still in the store. For a new build, pick a current ECU.

| ECU | Engines | Connector | For a new build | Buy |
|---|---|---|---|---|
| [Proteus](Proteus-Manual) | Up to 12 cylinders, dual electronic throttle | TE Ampseal 93 pin | [super uaEFI](super-uaEFI) or [rusEFI Huge](rusEFI-Huge) | [Shop](https://www.shop.rusefi.com/shop/p/spring-blade-cyy7n) |
| [microRusEFI](microRusEFI-Manual) | 4 cylinders, single electronic throttle | 48 pin | [nano](nano), [uaEFI](uaEFI) or [uaEFI 121](uaefi121) | [Shop](https://www.shop.rusefi.com/shop/p/microrusefi-assembled-ecu-development-module) |

## More rusEFI hardware

* [Hellen One Platform](Hellen-One-Platform): build an ECU from existing functional blocks
* [rusefi-gpec](rusefi-gpec): rusEFI on GPEC hardware
* [Purple Gateway](purple-gateway): engine data over CAN for an OEM transmission control unit
* Dashes: [wide10](wide10.25), [combo10](combo10)
* [Other Hardware](Other-Hardware): CAN modules, wideband controllers, GDI drivers

Unified rusEFI firmware runs on a wide array of boards with stm32f4 and stm32f7 microcontrollers, and even some OEM hardware like GPEC2!

<img width="1040" alt="image" src="https://github.com/user-attachments/assets/c129054d-4964-4651-95c2-244f85184591" />

## FAQ

### Buying

*__Q:__ Does this come with a base map?*  
__A:__ Please see [Does This Come With a Base Map?](Basemap)

*__Q:__ What is the return and warranty policy?*  
__A:__ See [Returns and Warranty](returns-and-warranty)

*__Q:__ My order has shipped - how do I track it, and what if it goes missing?*  
__A:__ See [Shipping](Shipping)

### Using your ECU

*__Q:__ What pin do I use for tachometer output?*  
__A:__ There is no single right answer. It really depends on what kind of electrical signal is your tachometer expecting. Is it low-side driven? +5v logic signal driven? +12v logic signal driven?

*__Q:__ What are these four status LEDs close to main processor?*  
__A:__ Many rusEFI boards have four status LEDs. See [LED States](LED-states).

*__Q:__ Why have a battery holder?*  
__A:__ So that log file names could include the current time stamp. That functionality is the only reason for battery holder.  

### Building your own hardware

*__Q:__ This is all very cool but you guys do not have a Plug-and-Play for my Trabant. I think I will go and make a new rusEFI board just for my Trabant*  
__A:__ At rusEFI we love cool new projects, but we are a really small team and only have so much time to work on rusEFI.  
We already have lots of different hardware configurations and we would suggest using one of the existing wire-in versions.  
Nobody is stopping you from making your own board, but we cannot guarantee any support for that board or assistance with building it.  
If you proceed then please consider making a P&P adapter board design based on [Hellen](Hellen-One-Platform), [Proteus](https://github.com/mck1117/proteus/), or microRusEFI. See also [Custom Firmware](Custom-Firmware)

*__Q:__ How do I make my own board?*  
__A:__ [Hellen One Platform](Hellen-One-Platform) is a way to build an ECU from existing functional blocks like knock detection module and wideband controller module.

*__Q:__ What EDA are you guys using for your open source hardware?*  
__A:__ rusEFI prefers KiCad. A few legacy pieces are still using KiCad 4 and 5. While many EDAs have many cool features, KiCad gives rusEFI uniformity and consistency.

See also [rusEFI hardware in the GitHub repo](https://github.com/rusefi/rusefi/tree/master/hardware)

*__Q:__ Exciting! What soldering iron is best?*  
__A:__ Please see [FAQ Why No Self Assembly](FAQ-Why-No-Self-Assembly)

*__Q:__ I would like to fabricate and sell in my country.*  
__A:__ See [Royalty](Royalty)
