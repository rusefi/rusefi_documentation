# rusEFI Calibration Via CAN

## Summary

**For CAN tuning, we recommend [candleLight](CAN#candlelight-adapters).**
Buy an adapter with candleLight preinstalled or
[switch a compatible CANable from PCAN firmware](#switch-to-candlelight).
For Windows x64, choose a single-channel adapter with a 48 MHz CAN clock.

Windows normally loads its built-in WinUSB driver automatically for candleLight.
This avoids the PEAK driver requirement. On some Windows 11 systems, we've
seen the tuner detect a PCAN adapter but time out waiting for the ECU.
The [pcan_pro_x maintainer](https://github.com/moonglow/pcan_pro_x/issues/16)
also notes that the project's default firmware no longer works with PEAK drivers.

## Connect with candleLight

1. Plug in the adapter. On Windows x64, use a tuner build with candleLight
   support. On Linux, [set up SocketCAN](CAN#candlelight-adapters).
2. Connect CAN-H, CAN-L and ground to the ECU's primary CAN bus. A stock
   uaEFI uses 500 kbit/s.
3. Power the ECU and start the [rusEFI tuner](Console#connecting-over-can).
   If prompted, select `candleLight:<device>` on Windows or `SocketCAN` on
   Linux and click **Connect**.

You can now read, edit and burn a calibration. To use TunerStudio instead,
start the tuner's [CAN proxy](TS-over-CAN).

## Switch to candleLight

These steps replace the firmware on a supported CANable adapter. For a
genuine PEAK PCAN-USB, [keep the PEAK firmware](#pcan).

1. Open the [CANable Updater](https://canable.io/updater/) in Chrome.
   Select your exact board. If it isn't listed, stop.
2. Unplug the adapter, set its **BOOT** jumper or hold its **BOOT** button,
   then plug it back in.
3. Select **candlelight**, click **Connect and Update** and choose
   **STM32 BOOTLOADER**. Wait for the update to finish.
4. Unplug the adapter, return **BOOT** to normal and
   [reconnect](#connect-with-candlelight).

## PCAN
It works! https://www.youtube.com/watch?v=Mwgq26M5-JY

For a genuine PCAN-USB on Windows, install the [PEAK driver](https://www.peak-system.com/),
connect the adapter to the ECU and select `PCAN` in the tuner if prompted.

[PCAN tuning demonstration](https://youtu.be/Mwgq26M5-JY)

![PCAN connection in the rusEFI tuner](Images/console/Console_PCAN.png)

## ELM327

ELM327 should have worked, but it does not.

With more than a dozen magic commands, it's possible to switch ELM327 device into binary transition with serial communication between calibration software and ELM327 acting as a bridge. At the moment we have a very odd bug making the overall solution not working.

See [https://canhacker.com/ch-obd-m02/](https://canhacker.com/ch-obd-m02/) for a great pinout image. Yes, both GND are needed for reliable ELM327 operation.

## ISO-TP

[ISO-TP](PDFs/ISO-15765-2-2004.pdf) splits tuning messages into CAN frames.
See the [Java implementation](https://github.com/rusefi/rusefi/tree/master/java_console/io/src/main/java/com/rusefi/io/can/isotp)
and [forum discussion](https://rusefi.com/forum/viewtopic.php?f=5&t=2233).
