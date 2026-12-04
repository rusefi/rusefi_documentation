# rusEFI on GPEC hardware

🔴Community support ONLY 🔴 https://www.facebook.com/groups/rusEfi 🔴 [Discord](https://github.com/rusefi/rusefi/wiki/Discord)🔴 [Commercial Support](https://www.shop.rusefi.com/shop/p/details-about-rusefi-ecu-technical-support) 🔴

Flashing a GPEC2 or GPEC2A with rusEFI replaces the factory software. The current firmware is intended for standalone engine management and engine swaps.

- **Factory CAN integration is limited.** The GPEC2A has CAN-C cranking profiles for the Durango SRT and Hellcat that read Park/Neutral permission from the transmission control unit (TCU). Full factory network integration, including the engine-to-transmission messages needed to run an 8HP, is still unsupported.
- **Automatic transmission control is unsupported.** The firmware cannot shift the Chrysler 62TE six-speed, even when the donor ECU has the solenoid drivers. A swap that retains an automatic transmission needs a separate transmission control solution. [TCU status](https://wiki.rusefi.com/TCU-status/).

## GPEC2

grey + brown connectors: [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/dodge-gpec2/)

2010–2014: Grand Cherokee WK2 / Wrangler JK-FL (2010), 300C LD / Charger LD / Durango WK2

3 MB of internal flash and 128 KB of on-chip SRAM 🔴low RAM, not much Lua potential 🔴

## GPEC2A

grey + tan connectors: [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/dodge-gpec2a/)

4 MB of internal flash and 256 KB of on-chip SRAM 🟢 better RAM, better Lua potential 🟢

### GPEC2A donor hardware

The counts below refer to factory-wired channels. The same grey and tan connectors appear on ECUs with different output drivers.

| Donor vehicle | Ignition channels | Injector channels | Factory automatic transmission control | Other hardware differences |
| --- | ---: | ---: | --- | --- |
| 2017 Dodge Grand Caravan 3.6L V6 | 6 | 6 | Integrated 62TE. Six shift-solenoid outputs on C1-1 through C1-6, torque converter clutch on C1-28, and line pressure solenoid on C1-29. | Three gearbox VR speed inputs on C1-8, C1-10 and C1-11. Fluid temperature on C1-19 and line pressure feedback on C1-20. |
| Chrysler Pacifica 3.6L V6 (2016 build) | 6 | 6 | The 948TE nine-speed has its own TCU. All six 62TE shift-driver footprints are empty on the inspected ECU. | Three dual-channel injector drivers are fitted. The fourth footprint is empty. |
| 2018 Dodge Durango 3.6L V6 | 6 | 6 | Separate eight-speed TCU. | Four variable valve lift solenoid outputs and an electric EGR valve (second H-bridge). |
| 2018 Dodge Durango SRT 6.4L V8 | 8 | 8 | Separate eight-speed TCU. | Four cylinder-deactivation solenoid outputs and a short runner valve control. |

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

GPEC uses Hall-effect crank and cam inputs. The integrated 62TE uses variable-reluctance gearbox speed sensors. The ECU drives ignition coils through internal ignition drivers. [GPEC shifter conversion board](https://rusefi.com/docs/pinouts/gpec-shifter/)

## Is this open source?

A: core firmware is open source, but NXP port is not. You cannot make your own rusEFI GPEC units until you develop your own NXP port.

## How can I change the firmware if it's closed source?

A: two options: you either use Lua, or you contribute to open source code rusEFI
