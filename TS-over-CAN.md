# TunerStudio Over CAN

TunerStudio does not communicate with CAN adapters directly. The rusEFI tuner
bridges ISO-TP over CAN to TCP for TunerStudio. For
[candleLight on Windows x64](CAN#candlelight-adapters), use the graphical
proxy in a tuner build with candleLight support.

To use the GUI proxy, first connect the tuner to the ECU over CAN, then choose
**Tools > TunerStudio via CAN Proxy** and connect TunerStudio to
`localhost:29001`. The tuner closes its own session and reopens the same
adapter for the proxy. Choose **Stop proxy and return to tuning** to reconnect.

To start a command-line connector without the tuner window:

1. Use PCAN on Windows or macOS (macOS needs the free [MacCAN](https://www.mac-can.com) `pcbusb` library installed via Homebrew), or SocketCAN on Linux, including Linux candleLight adapters.
2. In the bundle bin folder, run `pcan_connector.bat` for Windows PCAN or `socketcan_connector.sh` for Linux SocketCAN.
3. Connect TS to localhost port 29001.
4. Report results at <https://rusefi.com/forum/viewtopic.php?f=5&t=2233>
