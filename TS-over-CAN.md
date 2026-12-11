# TunerStudio Over CAN

rusEFI TS communication could go over CAN wires. Definitely much slower than USB, but should be much more noise tolerant!

As of today, TunerStudio does not communicate with CAN dongles directly, so we have rusEFI proxy software with ISO/TP on the CAN dongle side, and TCP/IP for TunerStudio.

The simplest way is from rusEFI Tuner: connect to the ECU over CAN, then choose **Tools > TunerStudio via CAN Proxy** and connect TunerStudio to localhost port 29001. The tuner stops its own tuning session while the proxy runs and shows how much data is relayed; **Stop proxy and return to tuning** brings it back.

Without the tuner window, use the command-line connector:

1. Have relevant hardware: PCAN for Windows or macOS (macOS needs the free [MacCAN](https://www.mac-can.com) `pcbusb` library installed via Homebrew) or SocketCAN for Linux; see [CAN hardware options](CAN#hardware-options).
2. In the bundle bin folder, execute pcan_connector.bat or socketcan_connector.sh
3. Connect TS to localhost port 29001.
4. Report results at <https://rusefi.com/forum/viewtopic.php?f=5&t=2233>
