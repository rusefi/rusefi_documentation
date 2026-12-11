# 2020 Dodge Challenger RWD V8-5.7L — PCM pinout

Transcribed from [2020-challenger-5.7-ecu.pdf](2020-challenger-5.7-ecu.pdf) (ALLDATA "Engine Controls" wiring diagram, Powertrain Management, Electrical - Interactive Color (Non OE), diagram pages 1-5 = PDF pages 2-6, sheets 701239-701243; PDF page 1 carries only the vehicle heading, and each "Page n of 5" caption is printed below the preceding diagram). The vehicle printed in the PDF, "2020 Dodge Challenger RWD V8-5.7L", agrees with the file name. The drawing is shared with the 6.4L and SRT variants: the short runner solenoid valve is marked (6.4L), splice SD511D is marked (SRT), and several component locations are printed separately for 5.7L and 6.4L.

Powertrain Control Module (PCM), located right rear of engine compartment. Two connectors, C1 and C2, each drawn with terminals 1-96. C1 pins 1-50 are on diagram page 1, C1 pins 51-96 on page 2, C2 pins 1-50 on page 4 and C2 pins 51-96 on page 5. Wires run from sheet to sheet through numbered continuation lines at the sheet edges; the "Connects to" column gives the far end after following them.

Connectors covered:

| Connector | Pins | Role |
|-----------|------|------|
| C1 | 96 | Chassis side: battery and ignition feeds, grounds, CAN C, LIN bus, accelerator pedal sensor, A/C pressure, fuel pressure and fuel tank pressure, clutch upstop, ASD and fuel pump relay controls, starter, radiator fans, A/C clutch, purge, evap system monitor |
| C2 | 96 | Engine side: injectors, coils, MDS/VCT solenoids, skip shift and reverse lock-out solenoids, crank/cam, knock, MAP/ECT/IAT/EOT/oil pressure, O2 sensors and heaters, electronic throttle, short runner valve, generator |

Chrysler circuit codes (K11, F342, D27, ...) are printed on each wire at the PCM and are given in the Circuit column. Wire colors are abbreviated as in the source (BLK black, BRN brown, RED, GRN green, YEL yellow, BLU blue, VIO violet, WHT white, GRY grey, ORG orange, PNK pink, TAN; DK = dark). Function text is kept as printed, including "O/P" for output. Unlisted pins are not connected in this diagram.

## C1 — chassis side connector (96-pin)

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| 17 | T17 | YEL/VIO | CLUTCH UPSTOP SIG | Radio frequency hub module C1 pin 15 (CLUTCH UPSTOP SIG) via XY250A pin 16 |
| 22 | K181 | BRN/YEL | FUEL PRESS SIG | Fuel pressure sensor pin 1 (FUEL PRESS SIG) via XY200A pin 3 |
| 23 | F914 | PNK/BRN | FUSED IGN SW O/P (RUN/START) | Front PDC pin 37B, fuse 37 (10 A), hot with run/start relay energized |
| 33 | D28 | YEL | CAN C (-) | Computer data lines system |
| 39 | T26 | DK GRN/ORG | CLUTCH UPSTOP SIG | Clutch interlock switch (M/T) pin 1 (CLUTCH UPSTOP SIG) |
| 42 | K914 | BRN/WHT | SENS GND | Air conditioning system |
| 44 | C18 | BLU/BRN | A/C PRESS SIG | Air conditioning system |
| 48 | K859 | BRN/DK BLU | 5V SPLY | Fuel tank pressure sensor pin 3 (5V SPLY) via XY251A pin 9 |
| 52 | Z903 | BLK | GND | Ground G101 |
| 53 | Z903 | BLK | GND | Ground G101 |
| 54 | K917 | BRN/TAN | SENS GND | Fuel tank pressure sensor pin 2 (SENS GND) via XY251A pin 10 |
| 55 | D511 | WHT/TAN | LIN BUS | SD511D (SRT): computer data lines system; and via XY250A pin 18 and XY512A pin 8 to SD511K -> active exhaust valve 1 pin 2 and active exhaust valve 2 pin 2 (LIN BUS) |
| 57 | D27 | TAN/WHT | CAN C (+) | Computer data lines system |
| 67 | K400 | BRN/VIO | APP SENS GND 2 | Accelerator pedal position sensor pin 4 |
| 68 | K167 | BRN/YEL | APP SENS GND 1 | Accelerator pedal position sensor pin 3 |
| 69 | K854 | VIO/BRN | 5V SPLY | SK854B: accelerator pedal position sensor pin 6 (APP 5V 2); A/C pressure transducer pin 1 (5V SPLY, BRN/VIO) |
| 70 | K108 | VIO/GRY | ESM SIG | Evap system monitor switch pin 2 (ESM SIG) via XY250A pin 11 |
| 72 | Z903 | BLK | GND | Ground G101 |
| 73 | N9 | DK BLU | FUEL PUMP RLY CTRL | Fuel pump relay coil pin 86 (rear PDC pin 72C) via XY250A pin 24 |
| 74 | F342 | BRN/WHT | ASD CTRL O/P | SF342E (ASD relay output via fuse 34, 25 A) |
| 75 | F342 | BRN/WHT | ASD CTRL O/P | SF342E |
| 76 | F342 | BRN/WHT | ASD CTRL O/P | SF342E |
| 78 | N112 | DK BLU/ORG | RAD FAN RLY CTRL | Cooling fans system |
| 79 | C13 | BLU/ORG | A/C CLUTCH CTRL | Air conditioning system |
| 80 | K51 | BRN/WHT | ASD RLY CTRL | Auto shut down relay coil pin 85 (front PDC pin 63D) |
| 81 | T752 | DK GRN/ORG | STRTR CTRL | Starting/charging system |
| 82 | N201 | DK BLU/GRN | LO SPD RAD FAN CTRL | Cooling fans system |
| 88 | N7 | DK BLU/ORG | FUEL TANK PRESS SIG | Fuel tank pressure sensor pin 1 (FUEL TANK PRESS SENS SIG) via XY251A pin 8 |
| 91 | K29 | WHT/BRN | APP SIG 2 | Accelerator pedal position sensor pin 5 |
| 92 | K23 | BRN/WHT | APP SIG 1 | Accelerator pedal position sensor pin 2 |
| 93 | K852 | GRY/BLU | 5V SPLY | Accelerator pedal position sensor pin 1 (5V SPLY) |
| 94 | K52 | DK BLU/WHT | EVAP PURGE CTRL | Evap/purge solenoid pin 1 (EVAP PRG CTRL) via XY200A pin 21 |
| 96 | A209 | RED | FUSED B (+) | Front PDC pin 31B, fuse 31 (25 A), hot at all times |

Both pin 17 and pin 39 are printed "CLUTCH UPSTOP SIG": pin 17 runs to the radio frequency hub module and pin 39 to the clutch interlock switch.

Component locations (pages 1-2): fuel tank pressure sensor — no location printed; clutch interlock switch (M/T) — on clutch master cylinder; radio frequency hub module — under center of hat shelf; fuel pump module — under left side of rear seat, in left side of fuel tank; body control module — right end of dash; accelerator pedal position sensor — top of accelerator pedal assembly; A/C pressure transducer — left side of engine compartment; evap system monitor switch — on evap canister assembly; active exhaust valve 1 — on rear of left exhaust; active exhaust valve 2 — at rear of right exhaust. Splices: SK854B — left center rear of engine compartment, in headlamp & dash harness; SF342E — right rear of engine compartment, in headlamp & dash harness; SD511D (SRT) — left center rear of engine compartment, in headlamp & dash harness; SD511K — behind left center of rear bumper, in ADS jumper harness.

Sensor and switch pinouts as printed: accelerator pedal position sensor — 1 5V SPLY (GRY/BLU), 2 APP SIG 1 (BRN/WHT), 3 APP SENS GND 1 (BRN/YEL), 4 APP SENS GND 2 (BRN/VIO), 5 APP SIG 2 (WHT/BRN), 6 APP 5V 2 (VIO/BRN). Fuel tank pressure sensor — 1 FUEL TANK PRESS SENS SIG (DK BLU/ORG), 2 SENS GND (BRN/TAN), 3 5V SPLY (BRN/DK BLU). Clutch interlock switch — 1 CLUTCH UPSTOP SIG (DK GRN/ORG), 2 CLUTCH INTERLOCK SIG (YEL/ORG, circuit T141, via XY250A pin 17 to radio frequency hub module C1 pin 7), 3 GND (BLK, G102). Evap system monitor switch — 1 GND (BLK, G917A), 2 ESM SIG (VIO/GRY). A/C pressure transducer — only pin 1 5V SPLY (BRN/VIO) is drawn here.

## C2 — engine side connector (96-pin)

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| 1 | K454 | BRN/ORG | SOL CTRL 7 | Multi displacement system solenoid (cylinder 7) pin 1 via XY270A pin 4 |
| 4 | G6 | VIO/GRY | OIL PRESS SENS | Oil pressure sensor pin 1 (OIL PRESS SENS) |
| 6 | K452 | BRN/BLU | SOL CTRL 4 | Multi displacement system solenoid (cylinder 4) pin 1 via XY270A pin 2 |
| 8 | K11 | BRN/YEL | INJ CTRL 1 | Fuel injector 1 pin 1 |
| 9 | K12 | BRN/DK BLU | INJ CTRL 2 | Fuel injector 2 pin 1 |
| 10 | K13 | BRN/BLU | INJ CTRL 3 | Fuel injector 3 pin 1 |
| 11 | K14 | BRN/TAN | INJ CTRL 4 | Fuel injector 4 pin 1 |
| 12 | K2 | VIO/ORG | ECT SIG | Engine coolant temperature sensor pin 1 |
| 13 | K242 | BRN/WHT | KS 2 SIG | Knock sensor 2 pin 1 |
| 14 | K42 | DK BLU/YEL | KS 1 SIG | Knock sensor 1 pin 1 |
| 19 | K141 | DK BLU/YEL | O2 1/2 SIG | Oxygen sensor 1/2 pin 4 |
| 20 | K904 | DK BLU/DK GRN | O2 RTN DWNSTRM | SK904B: oxygen sensor 1/2 pin 3 and oxygen sensor 2/2 pin 3 (O2 RTN DNSTRM) |
| 21 | K243 | BRN | O2 2/2 SIG | Oxygen sensor 2/2 pin 4 |
| 22 | K442 | DK BLU | VCT CTRL | Variable camshaft timing solenoid pin 2 (VCT CTRL) via XY270A pin 5 |
| 24 | K99 | BRN/GRN | O2 1/1 HTR CTRL | Oxygen sensor 1/1 pin 1 |
| 25 | K453 | BRN/DK GRN | SOL CTRL 6 | Multi displacement system solenoid (cylinder 6) pin 1 via XY270A pin 3 |
| 26 | K33 | DK BLU/GRN | SKIP SHIFT CTRL | Skip shift solenoid (M/T) pin B |
| 27 | not printed | DK BLU/BLU | REV LOCK-OUT CTRL | Reverse lock out solenoid (M/T) pin B (REV LCK OUT CTRL) |
| 31 | K451 | BRN/WHT | SOL CTRL 1 | Multi displacement system solenoid (cylinder 1) pin 1 via XY270A pin 1 |
| 32 | K20 | BRN/GRY | GEN FIELD CTRL | Starting/charging system |
| 33 | K447 | TAN/YEL | ETC MTR (+) | Throttle body pin 1 |
| 34 | K448 | TAN/ORG | ETC MTR (-) | Throttle body pin 2 |
| 35 | A804 | RED/VIO | GEN SNS | Starting/charging system |
| 37 | K924 | WHT/BRN | KS 2 RTN | Knock sensor 2 pin 2 |
| 38 | K942 | BRN/GRN | KS 1 RTN | Knock sensor 1 pin 2 |
| 39 | K41 | DK BLU/BLU | O2 1/1 SIG | Oxygen sensor 1/1 pin 4 |
| 40 | K902 | BRN/DK GRN | O2 RTN UPSTREAM | SK902H: oxygen sensor 1/1 pin 3 and oxygen sensor 2/1 pin 3 (O2 RTN UPSTREAM) |
| 41 | K43 | DK BLU/GRN | O2 2/1 SIG | Oxygen sensor 2/1 pin 4 |
| 43 | G24 | VIO/BRN | EOT SIG | Oil temperature sensor pin 2 |
| 44 | K21 | DK BLU/GRN | IAT SIG | Intake air temperature sensor pin 1 |
| 45 | K1 | VIO/BRN | MAP SIG | Manifold absolute pressure sensor pin 1 |
| 48 | K299 | BRN/WHT | O2 1/2 HTR CTRL SPLY | Oxygen sensor 1/2 pin 1 (O2 1/2 HTR CTRL) |
| 49 | K18 | DK BLU/ORG | COIL CTRL 3 | Ignition coil 3 pin 1 |
| 50 | K17 | DK BLU/TAN | COIL CTRL 2 | Ignition coil 2 pin 1 |
| 51 | K19 | DK BLU/DK GRN | COIL CTRL 1 | Ignition coil 1 pin 1 |
| 53 | K238 | DK BLU/GRN | SRV ACT CTRL SIG | Short runner solenoid valve pin 3 (6.4L) |
| 60 | K237 | DK BLU/YEL | SRV SENSE O/P | Short runner solenoid valve pin 4 (6.4L) |
| 65 | K922 | BRN/DK BLU | TP SENS RTN | Throttle body pin 6 |
| 66 | K900 | DK BLU/DK GRN | SENS GND | SK900G: camshaft position sensor pin 2, fuel pressure sensor pin 2, manifold absolute pressure sensor pin 2; also oil pressure sensor pin 2 |
| 67 | F855 | PNK/YEL | 5V SPLY | SF855B: throttle body pin 4, crankshaft position sensor pin 1, oil pressure sensor pin 3 |
| 68 | K915 | BRN/WHT | SENS GND | SK915G: oil temperature sensor pin 1, intake air temperature sensor pin 2; also engine coolant temperature sensor pin 2 |
| 72 | K199 | BRN/VIO | O2 2/1 HTR CTRL | Oxygen sensor 2/1 pin 1 |
| 73 | K15 | DK BLU/GRY | COIL CTRL 4 | Ignition coil 4 pin 1 |
| 74 | K16 | DK BLU/YEL | COIL CTRL 5 | Ignition coil 5 pin 1 |
| 75 | K10 | DK BLU/ORG | COIL CTRL 6 | Ignition coil 6 pin 1 |
| 76 | K97 | BRN | COIL CTRL 7 | Ignition coil 7 pin 1 |
| 77 | K98 | DK BLU/YEL | COIL CTRL 8 | Ignition coil 8 pin 1 |
| 79 | K38 | BRN/ORG | INJ CTRL 5 | Fuel injector 5 pin 1 |
| 80 | K58 | BRN/VIO | INJ CTRL 6 | Fuel injector 6 pin 1 |
| 81 | K26 | BRN/YEL | INJ CTRL 7 | Fuel injector 7 pin 1 |
| 82 | K28 | BRN/BLU | INJ CTRL 8 | Fuel injector 8 pin 1 |
| 85 | K44 | DK BLU/GRY | CMP SIG | Camshaft position sensor pin 3 |
| 86 | K24 | BRN/BLU | CKP SIG | Crankshaft position sensor pin 3 |
| 87 | F856 | YEL/PNK | 5V SPLY | SF856G: camshaft position sensor pin 1, fuel pressure sensor pin 3, manifold absolute pressure sensor pin 3 |
| 88 | K925 | DK BLU/GRY | CKP GND | Crankshaft position sensor pin 2 |
| 89 | K22 | BRN/ORG | TP 1 SIG | Throttle body pin 5 |
| 90 | K122 | BRN/DK GRN | TP 2 SIG | Throttle body pin 3 |
| 96 | K399 | BRN/GRY | O2 2/2 HTR CTRL | Oxygen sensor 2/2 pin 1 |

Component locations (pages 2-5): MDS solenoids (A/T) — under intake manifold, at cylinders 1, 4, 7 and 6 (pin 2 GND, BLK, to SP479 -> XY270A pin 6 -> G703); variable camshaft timing solenoid — top front of engine (pin 1 GND, BLK, to SP479); camshaft position sensor — front of right cylinder bank; crankshaft position sensor — right rear of engine block; skip shift solenoid (M/T) and reverse lock out solenoid (M/T) — left side of transmission; fuel pressure sensor — rear of right cylinder bank; manifold absolute pressure sensor — left rear of engine; evap/purge solenoid — left rear of engine (5.7L) / right rear of engine (6.4L); fuel injectors 7, 1, 5, 3 — printed "top of fuel injectors left bank cylinder"; fuel injectors 8, 6, 4, 2 — printed "top of fuel injectors right bank cylinder"; oil temperature sensor — right front of engine block; intake air temperature sensor — top front of engine (5.7L) / left front side of engine (6.4L); oil pressure sensor — right front of engine block; knock sensor 2 — right side of engine block; knock sensor 1 — left side of engine block; oxygen sensor 2/1 — in right exhaust manifold; oxygen sensor 1/1 — in left exhaust manifold; oxygen sensor 1/2 — in left exhaust, in catalytic converter; oxygen sensor 2/2 — in right exhaust, in catalytic converter; throttle body — top left front of engine; short runner solenoid valve (6.4L) — center rear of engine; engine coolant temperature sensor — left front of engine; ignition coils 5, 1, 3, 7 — printed "top of ignition coils left bank cylinder"; ignition coils 4, 6, 2, 8 — printed "top of ignition coil right bank cylinder"; ignition capacitor — rear of left cylinder bank. Splices: SK900G, SF856G, SK915G, SK902H — right rear of engine compartment, in engine harness; SK904B, SF855B, SF343L — right rear of engine, in engine harness; SF342C — rear of right cylinder bank (5.7L) / rear of left cylinder bank (6.4L), in engine harness.

Sensor pinouts as printed: CMP sensor — 1 5V SPLY (YEL/PNK), 2 SENS GND (DK BLU/DK GRN), 3 CMP SIG (DK BLU/GRY). CKP sensor — 1 5V SPLY (PNK/YEL), 2 CKP GND (DK BLU/GRY), 3 CKP SIG (BRN/BLU). Fuel pressure sensor — 1 FUEL PRESS SIG (BRN/YEL), 2 SENS GND (DK BLU/DK GRN), 3 5V SPLY (YEL/PNK). MAP — 1 MAP SIG (VIO/BRN), 2 SENS GND (DK BLU/DK GRN), 3 5V SPLY (YEL/PNK). Oil pressure sensor — 1 OIL PRESS SENS (VIO/GRY), 2 SENS GND (DK BLU/DK GRN), 3 5V SPLY (PNK/YEL). EOT — 1 SENS GND (BRN/WHT), 2 EOT SIG (VIO/BRN). IAT — 1 IAT SIG (DK BLU/GRN), 2 SENS GND (BRN/WHT). ECT — 1 ECT SIG (VIO/ORG), 2 SENS GND (BRN/WHT). Knock sensor 1 — 1 DK BLU/YEL, 2 BRN/GRN. Knock sensor 2 — 1 BRN/WHT, 2 WHT/BRN. Throttle body — 1 ETC MTR (+) (TAN/YEL), 2 ETC MTR (-) (TAN/ORG), 3 TP 2 SIG (BRN/DK GRN), 4 5V SPLY (PNK/YEL), 5 TP 1 SIG (BRN/ORG), 6 TP SENS RTN (BRN/DK BLU). Oxygen sensors 1/1 and 2/1 — 1 HTR CTRL, 2 GND (BLK, G703), 3 O2 RTN UPSTREAM (BRN/DK GRN), 4 SIG. Oxygen sensors 1/2 and 2/2 — 1 HTR CTRL, 2 GND (BLK, G703), 3 O2 RTN DNSTRM (DK BLU/DK GRN), 4 SIG. Short runner solenoid valve (6.4L) — 1 FSD ASD RLY O/P (BRN/YEL), 2 GND (BLK, G703), 3 SRV ACT CTRL SIG (DK BLU/GRN), 4 SRV SENSE O/P (DK BLU/YEL). Skip shift solenoid — A ASD CTRL O/P (BRN), B SKIP SHIFT CTRL (DK BLU/GRN). Reverse lock out solenoid — A ASD CTRL O/P (BRN), B REV LCK OUT CTRL (DK BLU/BLU). Evap/purge solenoid — 1 EVAP PRG CTRL (DK BLU/WHT), 2 GND (BLK, G703). Fuel injectors — pin 1 INJ CTRL, pin 2 BRN/WHT from SF342C. Ignition coils — pin 1 COIL CTRL, pin 2 FSD ASD RLY O/P (BRN/YEL) from SF343L.

## Power supply / relays (pages 1-3)

Front power distribution center assembly, right side of engine compartment:

- **Auto shut down relay** — coil pin 86 (PDC pin 63C, RED/TAN) and contact pin 30 (PDC pin 63A, RED/TAN) are both fed from splice SA381A, which is fed from the rear PDC fuse 4 (60 A, pin 4B, hot at all times). Coil pin 85 (PDC pin 63D, BRN/WHT, K51) -> PCM C1-80. Contact pin 87 (PDC pin 63B, WHT/RED) returns to PDC pin 34A and feeds fuse 34 (25 A) and fuse 35 (20 A).
- **Fuse 34 (25 A)** -> PDC pin 34B (BRN/WHT, F342) -> SF342E -> PCM C1-74/75/76 (ASD CTRL O/P) and, via XY200A pin 13 -> SF342C, fuel injectors 1-8 pin 2 and pin A of the skip shift and reverse lock out solenoids.
- **Fuse 35 (20 A)** -> PDC pin 35B (BRN/YEL) -> XY200A pin 2 -> SF343L -> ignition coils 1-8 pin 2 (FSD ASD RLY O/P), ignition capacitor pin 1, short runner solenoid valve pin 1 (6.4L).
- **Fuse 37 (10 A)**, hot with run/start relay energized -> PDC pin 37B (PNK/BRN, F914) -> PCM C1-23.
- **Fuse 31 (25 A)**, hot at all times -> PDC pin 31B (RED, A209) -> PCM C1-96 (FUSED B (+)).

Rear power distribution center assembly, rear right center of luggage compartment:

- **Fuel pump relay** — contact pin 30 (PDC pin 72A, VIO/RED) from fuse 21 (30 A, pin 21B, hot at all times); contact pin 87 (PDC pin 72B, DK BLU/ORG, N1) -> fuel pump module pin 5 (FUEL PMP CTRL O/P). Coil pin 86 (PDC pin 72C, DK BLU, N9) -> XY250A pin 24 -> PCM C1-73; coil pin 85 (PDC pin 72D, BLK) -> SZ922J -> G305.
- **Fuse 4 (60 A)**, hot at all times -> PDC pin 4B (RED/TAN) -> SA381A -> auto shut down relay pins 86 and 30.
- **Fuse 36 (15 A)**, hot at all times -> PDC pin 36B (RED/VIO) -> XY512A pin 10 -> SA395A -> active exhaust valve 1 pin 1 and active exhaust valve 2 pin 1 (FUSED B (+)).

Grounds: G101 — right front of engine compartment (PCM C1-52/53/72); G102 — right front of engine compartment (clutch interlock switch); G703 — right rear of engine compartment (MDS and VCT solenoids through SP479, evap/purge solenoid, all four O2 sensor GND pins, short runner solenoid valve); G305 — right front center of luggage compartment (fuel pump relay coil through SZ922J, active exhaust valves pin 3 through SZ922P and XY512A pin 7); G121 — under right front side of driver's seat (fuel pump module pin 3, BLK, Z916); G917A — under passenger's seat (evap system monitor switch).

Other modules on the same diagram (not PCM pins): body control module (right end of dash) connector C6 pins 11 CAN IHS (-) (WHT, D146) and 12 CAN IHS (+) (WHT/GRN, D145) to the computer data lines system, connector C5 pins 15 FUEL LVL SIG 2 (DK BLU/GRY, N5), 16 FUEL LVL SENSE RTN (BLK, G109) and 17 FUEL LVL SENS SIG (DK BLU/WHT, N4) to fuel pump module pins 1, 2 and 4; radio frequency hub module connector C1 pins 7 CLUTCH INTERLOCK SIG (YEL/ORG, T141) and 15 CLUTCH UPSTOP SIG (YEL/VIO, T17); active exhaust valves 1 and 2 — 1 FUSED B (+) (RED/VIO), 2 LIN BUS (WHT/TAN), 3 GND (BLK); cluster pins 12 CAN C (+) (BRN/WHT) and 13 CAN C (-) (YEL) to the computer data lines system.

Cross-check against the other 2020 Challenger diagrams: [2020-challenger-cooling.md](2020-challenger-cooling.md) prints C1-82 as "RAD FAN CTRL", circuit K175 DK BLU/GRN (or N201 BRN/BLU), where this diagram prints "LO SPD RAD FAN CTRL", circuit N201 DK BLU/GRN, and it draws the A/C pressure transducer 5V wire as VIO/BRN where this diagram prints BRN/VIO. [2020-challenger-starting.md](2020-challenger-starting.md) prints a PCM ground as C2-53 (BLK, Z902, G101); this diagram draws C2-53 as the 6.4L short runner valve signal and the G101 grounds on C1-52/53/72 (Z903). Other shared pins (C1-33/39/42/44/57/69/78/81, C2-12/66/68/87) agree.
