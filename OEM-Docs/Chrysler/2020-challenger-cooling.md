# 2020 Dodge Challenger RWD V8-5.7L — cooling fans

Transcribed from [2020-challenger-cooling.pdf](2020-challenger-cooling.pdf) (ALLDATA "Cooling Fans" wiring diagram, Radiator Cooling Fan, Electrical - Interactive Color (Non OE), diagram pages 1-2 = PDF pages 2-3, sheets 701445-701446; PDF page 1 carries only the vehicle heading, and the "Page 2 of 2" caption is printed below the first diagram). The vehicle printed in the PDF, "2020 Dodge Challenger RWD V8-5.7L", agrees with the file name.

The drawing is shared across engines. Branches are printed "6.2L" / "EXCEPT 6.2L", and the relay-driven fans are drawn in two alternatives, "SINGLE FAN" and "DUAL FAN"; the source does not say which of the two a 5.7L car has. The 5.7L follows the "except 6.2L" branches: three radiator fan relays in the front power distribution center. The charge air cooler temperature sensor, charge air cooler coolant pump and the PWM radiator cooling fan module with pins 1-3 are 6.2L only. Wire colors are abbreviated as in the source (BLK black, BRN brown, RED, GRN green, YEL yellow, BLU blue, VIO violet, WHT white, GRY grey, ORG orange, PNK pink, TAN; DK = dark). Pins not listed are not connected in this diagram.

## PCM pins (diagram page 1)

Powertrain control module — right rear of engine compartment.

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| C1-78 | N112 | DK BLU/ORG | RAD FAN RLY CTRL | Except 6.2L: SN112A -> radiator fan relay 3 coil pin 85 (front PDC pin 58D) and radiator fan relay 2 coil pin 85 (front PDC pin 57D) |
| C1-82 | K175 (or N201) | DK BLU/GRN (or BRN/BLU) | RAD FAN CTRL | Except 6.2L (DK BLU/GRN): radiator fan relay 1 coil pin 85 (front PDC pin 47D). 6.2L (BRN/BLU): radiator cooling fan module (6.2L) pin 3 via I3022A pin 4 |
| C1-43 | K222 | BRN/YEL | CAC SIG | Charge air cooler temperature sensor (6.2L) pin 1 via XY200A pin 12 |
| C1-69 | K854 | VIO/BRN | 5V SPLY | SK854B: accelerator pedal position sensor pin 6 (5V SPLY); except 6.2L: A/C pressure transducer pin 1 |
| C1-44 | C18 | BLU/BRN | A/C PRESS SIG | A/C pressure transducer pin 2 (A/C PRES SIG); through XY200A pin 9 on 6.2L high output |
| C1-42 | K914 | BRN/WHT | SENS GND | A/C pressure transducer pin 3; through XY200A pin 20 on 6.2L high output |
| C1-57 | D27 | TAN/WHT | CAN C (+) | Computer data lines system |
| C1-33 | D28 | YEL | CAN C (-) | Computer data lines system |
| C2-66 | K900 | DK BLU/DK GRN | SENS GND | SK900B: charge air cooler temperature sensor (6.2L) pin 2; engine controls system |
| C2-87 | F856 | YEL/PNK | 5V SPLY (printed "SV SPLY") | SF856B: engine controls system; 6.2L: A/C pressure transducer pin 1 |
| C2-12 | K2 | VIO/ORG | ECT SIG | Engine coolant temperature sensor pin 1 |
| C2-68 | K915 | BRN/WHT | SENS GND | SK915G (except 6.2L) / SK915B (6.2L): engine coolant temperature sensor pin 2; engine controls system |

The connector labels are printed "C2" under pin 66, "C1" under pin 33 and "C2" under pin 68. [2020-challenger-5.7-ecu.md](2020-challenger-5.7-ecu.md) prints C1-82 as "LO SPD RAD FAN CTRL", circuit N201 with DK BLU/GRN; this diagram pairs DK BLU/GRN with K175 and BRN/BLU with N201.

Sensor pinouts as printed: engine coolant temperature sensor (left rear of engine on 3.6L, left front of engine except 3.6L) — 1 ECT SIG (VIO/ORG), 2 SENS GND (BRN/WHT). A/C pressure transducer (left side of engine compartment) — 1 5V SPLY (VIO/BRN, or YEL/PNK), 2 A/C PRES SIG (BLU/BRN), 3 SENS GND (BRN/WHT). Charge air cooler temperature sensor (6.2L, rear of charge air cooler assembly) — 1 CAC SIG (BRN/YEL), 2 SENS GND (DK BLU/DK GRN). Accelerator pedal position sensor (top of accelerator pedal assembly) — only pin 6 5V SPLY (VIO/BRN) is drawn.

## Radiator fan relays (except 6.2L, diagram page 2)

Front power distribution center assembly — right side of engine compartment.

| Relay | Pin | PDC pin | Wire | Connects to |
|-------|-----|---------|------|-------------|
| Radiator fan relay 1 | 86 | 47C | PNK/GRN | SP2574 (fuse 39, 10 A, hot with run/start relay energized) |
| Radiator fan relay 1 | 85 | 47D | DK BLU/GRN | PCM C1-82 (RAD FAN CTRL) |
| Radiator fan relay 1 | 30 | 47A | VIO/RED | Front PDC pin 2B, fuse 2 (40 A), hot at all times |
| Radiator fan relay 1 | 87 | 47B | DK GRN/DK BLU | I3022A pin 1 |
| Radiator fan relay 1 | 87A | — | — | Not connected |
| Radiator fan relay 2 | 86 | 57C | PNK/GRN | SP2574 |
| Radiator fan relay 2 | 85 | 57D | DK BLU/ORG | SN112A -> PCM C1-78 (RAD FAN RLY CTRL) |
| Radiator fan relay 2 | 30 | 57A | DK BLU/DK GRN | I3022A pin 2 |
| Radiator fan relay 2 | 87 | 57B | BLK/VIO | Ground G102 |
| Radiator fan relay 2 | 87A | 57E | DK BLU/GRY | Radiator fan relay 3 pin 87A (front PDC pin 58E) |
| Radiator fan relay 3 | 86 | 58C | PNK/GRN | SP2574 |
| Radiator fan relay 3 | 85 | 58D | DK BLU/ORG | SN112A -> PCM C1-78 (RAD FAN RLY CTRL) |
| Radiator fan relay 3 | 30 | 58B | VIO/RED | Front PDC pin 18B, fuse 18 (50 A), hot at all times |
| Radiator fan relay 3 | 87 | 58A | DK BLU/DK GRN | I3022A pin 3 |
| Radiator fan relay 3 | 87A | 58E | DK BLU/GRY | Radiator fan relay 2 pin 87A (front PDC pin 57E) |

Fuse 39 (10 A), hot with run/start relay energized -> PDC pin 39B (PNK/GRN) -> SP2574 (right side of engine compartment, in headlamp & dash harness) -> pin 86 of all three relay coils. SN112A — right side of engine compartment, in headlamp & dash harness. The PCM switches the coil pin 85 side: C1-82 for relay 1, C1-78 for relays 2 and 3 together.

The four wires from the relays and G102 reach connector I3022A through a brace shared by the single fan and dual fan alternatives; the two DK BLU/DK GRN wires are assigned to I3022A pins 3 and 2 here by their drawing order (relay 3 pin 87 first, relay 2 pin 30 second).

As drawn, relay 3 pin 30 is the fuse 18 feed and pin 87 the fan feed, so the relay 2 / relay 3 pin 87A link carries battery voltage with both relays at rest. A series low-speed path for the dual fans would need relay 3 pins 30 and 87 the other way round; this is unresolved from the source.

## Fan connector I3022A (except 6.2L)

Single fan:

| I3022A pin | Harness wire | Fan-side wire | Connects to |
|------------|--------------|---------------|-------------|
| 4 | BLK/GRN (from G102) | BRN (Z903) | Radiator cooling fan module pin A (GND) |
| 3 | DK BLU/DK GRN | DK BLU (N24) | SP223A (in radiator fan harness): radiator cooling fan module pin B (RAD FAN MOTOR FEED 2) and radiator fan resistor pin 2 (RAD FAN HI/LO CTRL FEED) |
| 2 | DK BLU/DK GRN | — | Printed "(NOT USED)" |
| 1 | DK GRN/DK BLU | BLU | Radiator fan resistor pin 1 (RAD FAN MOTOR FEED 2) |

Dual fan:

| I3022A pin | Harness wire | Fan-side wire | Connects to |
|------------|--------------|---------------|-------------|
| 4 | BLK/GRN (from G102) | BLK | Radiator fan 2 pin A (GND) |
| 3 | DK BLU/DK GRN | DK BLU/DK GRN | Radiator fan 2 pin B (RAD FAN FEED) |
| 2 | DK BLU/DK GRN | DK BLU/DK GRN (N210) | Radiator cooling fan module pin A (RAD FAN HI/LO CTRL FEED) |
| 1 | DK GRN/DK BLU | DK GRN/DK BLU (N24) | Radiator cooling fan module pin B (RAD FAN MOTOR FEED 2) |

Component locations: radiator cooling fan module — behind center of radiator; radiator fan resistor — top center of fan shroud assembly; radiator fan 2 — behind left side of radiator; G102 — right front of engine compartment.

## 6.2L only (diagram page 1)

- **Radiator cooling fan module (6.2L)**, behind center of radiator — pin 1 FUSED B (+) (RED, A957) from I3022A pin 1 (RED/ORG) <- SA396A <- front PDC fuse 8 (50 A, pin 8B) and fuse 24 (50 A, pin 24B), both RED/ORG, hot at all times; pin 2 GND (BLK, Z933) -> I3022A pin 2 -> G102; pin 3 RAD FAN CTRL (WHT, K175) from I3022A pin 4 (BRN/BLU) <- PCM C1-82.
- **Charge air cooler coolant pump (6.2L)**, left front corner of engine compartment — pin 1 GND (BLK) -> G102; pin 2 FUSED B (+) (RED/BLU) from front PDC fuse 22 (40 A, pin 22B), hot at all times; pin 3 ASD CTRL O/P (BRN/WHT) from SF342E <- front PDC fuse 34 (25 A, pin 34B), hot with auto shut down relay energized; pin 4 LIN BUS (WHT/TAN) to the computer data lines system.

Splice locations: SK900B — right rear of engine, in engine harness; SK854B — left center rear of engine compartment, in headlamp & dash harness; SF856B — right rear side of engine, in engine harness; SK915B (6.2L) — right side of engine, in engine harness; SK915G (except 6.2L) — right rear of engine compartment, in engine harness.
