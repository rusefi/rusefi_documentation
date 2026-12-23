# rusEFI on GPEC hardware

available at [💲rusEFI Store💲](https://www.shop.rusefi.com/shop/p/gpec2a)

🔴Community support ONLY 🔴 https://www.facebook.com/groups/rusEfi 🔴 [Discord](https://github.com/rusefi/rusefi/wiki/Discord)🔴 [Commercial Support](https://www.shop.rusefi.com/shop/p/details-about-rusefi-ecu-technical-support) 🔴

In order to run rusEFI on this hardware, we wipe these units completely clean. Meaning there is no Dodge CANbus to integrate with 8hp until we develop a separate add-on package, there is no Chrysler 6 speed transmission support until we develop a separate add-on package. 

[🆕tuning sofrware🆕](https://rusefi.com/fw-private/rusefi_bundle_gpec2a_obfuscated_public.zip)

At the moment we support SLCAN and PCAN CANbus dongles for access.

## GPEC2A

grey + tan connectors: [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/dodge-gpec2a/)

4 MB of internal flash and 256 KB of on-chip SRAM 🟢 better RAM, better Lua potential 🟢

## GPEC2

grey + brown connectors: [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/dodge-gpec2/)

2010–2014: Grand Cherokee WK2 / Wrangler JK-FL (2010), 300C LD / Charger LD / Durango WK2

3 MB of internal flash and 128 KB of on-chip SRAM 🔴low RAM, not much Lua potential 🔴

## GPEC3

4 MB of internal flash and 256 KB of on-chip SRAM

See also [rusefi78](rusefi78)

https://www.youtube.com/shorts/rgvXWM_rNQI

Intro price plan is $300 for GPEC2 and $350 GPEC2A units flashed with rusEFI

## Connectors

GPEC2/GPEC2A grey 1924939-1

GPEC2A tan 1924941-2

wire dress assembly 1924779-1

smaller terminal 1924879-1 larger terminal 1924880-1

## Crank and coil types

GPEC uses all hall inputs, all dumb coil outputs. We have https://rusefi.com/docs/pinouts/gpec-shifter/ conversion board

## Is this open source?

A: core firmware is open source, but NXP port is not. You cannot make your own rusEFI GPEC units until you develop your own NXP port.

## How can I change the firmware if it's closed source?

A: two options: you either use Lua, or you contribute to open source code rusEFI

## Does this control my Caravan 62TE automatic transmission

A: at this point we have no plans to support direct transmission control, only CANbus like 8hp

<img width="452" height="451" alt="image" src="https://github.com/user-attachments/assets/dde66089-4e74-4380-afca-a22f178f9b9e" />

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/ffb25609-7bf7-4e7f-be6e-427abc582f62" />

LIN

<img width="768" height="573" alt="image" src="https://github.com/user-attachments/assets/90b17711-3dec-425f-b598-8ad1660b71e7" />
