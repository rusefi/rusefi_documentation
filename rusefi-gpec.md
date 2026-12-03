# rusEFI on GPEC hardware

In order to run rusEFI on this hardware, we wipe these units completely clean. Meaning there is no Dodge CANbus to integrate with 8hp until we develop a separate add-on package, there is no Chrysler 6 speed transmission support until we develop a separate add-on package. 

## GPEC2

grey + brown connectors: [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/dodge-gpec2/)

2010–2014: Grand Cherokee WK2 / Wrangler JK-FL (2010), 300C LD / Charger LD / Durango WK2

3 MB of internal flash and 128 KB of on-chip SRAM 🔴low RAM, not much Lua potential 🔴

## GPEC2A

grey + tan connectors: [⏩ Interactive Pinout ⏪](https://rusefi.com/docs/pinouts/dodge-gpec2a/)

4 MB of internal flash and 256 KB of on-chip SRAM 🟢 better RAM, better Lua potential 🟢

## GPEC3

4 MB of internal flash and 256 KB of on-chip SRAM

See also [rusefi78](rusefi78)

https://www.youtube.com/shorts/rgvXWM_rNQI

Intro price plan is $300 for GPEC2 and $350 GPEC2A units flashed with rusEFI
