# Hardware

We are selling eight universal ECUs. See [Mission-Statement](Mission-Statement)

🔴 Community support ONLY 🔴 [Support Statement](Support) 🔴 [Facebook group](https://www.facebook.com/groups/rusEfi) 🔴 [Discord](Discord) 🔴

[⏩ 2025 universal hardware matrix ⏪](https://docs.google.com/spreadsheets/d/1HJYltK4RPDa0RIg4GWNU_2hYVAgdOU0GPiVdebtVTzo)

[⏩ ECU Comparison - all eight boards, spec by spec ⏪](ECU-Comparison)

|                                                                                                                             | Features                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Connectors/Misc. Info                                                                           | Released in | Maximum recommended engine             |
|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------|----------------------------------------|
| [nano](nano) [💲Store](https://www.shop.rusefi.com/shop/p/nano)                                                              | Tiny ECU                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | superseal 26 pin                                                                                | 2025        | 1 or 2 cylinders                             |
| [uaEFI](uaEFI) [💲Store](https://www.shop.rusefi.com/shop/p/uaefi-ultra-affordable-efi)                                      | Ultra affordable with WBO controller and knock detection                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Molex miniFit                                                                                   | 2023        | 1-2-3-4-5-6 cylinder dual throttle body          |
| [uaEFI 121](uaefi121) [💲Store](https://www.shop.rusefi.com/shop/p/uaefi121)                                                 | Similar to uaEFI with metal enclosure and automotive connector                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | TE 121 pin                                                                                      | 2023        | 6 cylinder dual throttle body/8 cylinders wasted, up to 8 injectors          |
| [super-uaEFI](super-uaEFI) [💲Store](https://www.shop.rusefi.com/shop/p/super-uaefi)                                         | Similar to uaEFI with motorsports superseal connector                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | superseal 120 pin                                                                               | 2023        | 6 cylinder dual throttle body/8 cylinders wasted, up to 8 injectors          |
| [Huge](rusEFI-Huge) [💲Store](https://www.shop.rusefi.com/shop/p/rusefi-huge)                                                | Our most powerful ECU with dual WBO                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | superseal 120 pin                                                                               | 2023        | 12 cylinder, dual electronic throttles |
| [Power4GDI](Power4GDI) [💲Store](https://www.shop.rusefi.com/shop/p/gdi4ecu)                                                 | 4 cylinder GDI ECU                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | superseal 68 pin                                                                                 | 2024        | 4 cylinder GDI                         |
| [Proteus](Proteus-Manual) [💲Store](https://www.shop.rusefi.com/shop/p/spring-blade-cyy7n)                                   | Older larger unit<br/>+ 16 low-side outputs, limited to 3 amps each (injectors, relays, check engine light, etc)<br/>+ 12x ignition outputs (or general purpose 5v, 100mA push-pull)<br/>+ Dual electronic throttles<br/>+ 4x High-side 12v drivers, 1 amp each<br/>+ 4 thermistor analog inputs (2.7k pull-up resistor)<br/>+ 12 General purpose analog inputs<br/>+ Dual VR sensors (crank position, wheel speed)<br/>+knock detection<br/>+ 6 digital inputs (hall cam/crank position, wheel speed, clutch/brake switch, etc) | TE ampseal connectors: 93 pin<br/>rusEFI's older fully-featured shield                          | 2020        | 12 cylinder, dual electronic throttles |
| [microRusEFI](microRusEFI-Manual) [💲Store](https://www.shop.rusefi.com/shop/p/microrusefi-assembled-ecu-development-module) | about 10 analog inputs<br/>+ One VR/Hall input channel for crank sensor<br/>+ One Hall input channel for crank sensor<br/>+ 4 injector output channels<br/>+ 4 logic level coil control channels (external igniters could be needed for some coils)                                                                                                                                                                                                                                                                            | 48-pin connector<br/>On-board DBW<br/>USB, CAN<br/>open source hardware                         | 2019        | 4 cylinder, single electronic throttle |

[🆕rusefi-gpec🆕](rusefi-gpec)

Unified rusEFI firmware runs on a wide array of boards with stm32f4 and stm32f7 microcontrollers, and even some OEM hardware like GPEC2!

<img width="1040" alt="image" src="https://github.com/user-attachments/assets/c129054d-4964-4651-95c2-244f85184591" />

## FAQ

*__Q:__ This is all very cool but you guys do not have a Plug-and-Play for my Trabant. I think I will go and make a new rusEFI board just for my Trabant*  
__A:__ At rusEFI we love cool new projects, but we are a really small team and only have so much time to work on rusEFI.  
We already have lots of different hardware configurations and we would suggest using one of the existing wire-in versions.  
Nobody is stopping you from making your own board, but we cannot guarantee any support for that board or assistance with building it.  
If you proceed then please consider making a P&P adapter board design based on [Hellen](Hellen-One-Platform), [Proteus](https://github.com/mck1117/proteus/), or microRusEFI. See also [Custom Firmware](Custom-Firmware)

*__Q:__ What EDA are you guys using for your open source hardware?*  
__A:__ rusEFI prefers KiCad. A few legacy pieces are still using KiCad 4 and 5. While many EDAs have many cool features, KiCad gives rusEFI uniformity and consistency.

See also [rusEFI hardware in the GitHub repo](https://github.com/rusefi/rusefi/tree/master/hardware)

*__Q:__ What pin do I use for tachometer output?*  
__A:__ There is no single right answer. It really depends on what kind of electrical signal is your tachometer expecting. Is it low-side driven? +5v logic signal driven? +12v logic signal driven?

*__Q:__ What are these four status LEDs close to main processor?*  
__A:__ Many rusEFI boards have four status LEDs. See [LED States](LED-states).

*__Q:__ Does this come with a base map?*  
__A:__ Please see [Does This Come With a Base Map?](Basemap)

*__Q:__ Exciting! What soldering iron is best?*  
__A:__ Please see [FAQ Why No Self Assembly](FAQ-Why-No-Self-Assembly)

*__Q:__ Why have a battery holder?*  
__A:__ So that log file names could include the current time stamp. That functionality is the only reason for battery holder.  

*__Q:__ I would like to fabricate and sell in my country.*  
__A:__ See [Royalty](Royalty)

*__Q:__ What is the return and warranty policy?*  
__A:__ See [Returns and Warranty](returns-and-warranty)

*__Q:__ My order has shipped - how do I track it, and what if it goes missing?*  
__A:__ See [Shipping](Shipping)

*__Q:__ How do I make my own board?*  
__A:__ [Hellen One Platform](Hellen-One-Platform) is a way to build an ECU from existing functional blocks like knock detection module and wideband controller module.
