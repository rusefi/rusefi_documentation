# 2019 Jeep Grand Cherokee 4WD V6-3.6L — PCM pinout

Transcribed from [2019-Jeep-Truck-Grand-Cherokee-4WD-3.6-v6-ECU.pdf](2019-Jeep-Truck-Grand-Cherokee-4WD-3.6-v6-ECU.pdf) (ALLDATA "Engine Controls" wiring diagram, Powertrain Management, Electrical - Interactive Color (Non OE), diagram pages 1-5 = PDF pages 2-6, sheets 637586-637590; PDF page 1 carries only the vehicle heading, and each "Page n of 5" caption is printed below the preceding diagram). The vehicle printed in the PDF, "2019 Jeep Truck Grand Cherokee 4WD V6-3.6L", agrees with the file name, and the drawing is a V6: six fuel injectors, six ignition coils, intake and exhaust camshaft position (VVT) solenoids on both banks, four VVL solenoids, an EGR valve assembly and an EGR temperature sensor.

Powertrain Control Module (PCM), located right front of engine compartment. Two connectors, C1 and C2, each drawn with terminals 1-96.

Connectors covered:

| Connector | Pins | Role |
|-----------|------|------|
| C1 | 96 | Chassis side: power/ignition feeds, grounds, CAN C, crankshaft pulse outputs, APP sensor, A/C and fuel tank pressure, start/stop hood ajar switch, relay controls (ASD, fuel pump, vacuum pump, starter, fans, A/C clutch), purge |
| C2 | 96 | Engine side: injectors, coils, VVT/VVL/oil pump solenoids, EGR, crank/cam, knock, MAP/ECT/IAT/EOT/oil pressure, O2 sensors and heaters, electronic throttle, generator |

Chrysler circuit codes (K11, F342, D27, ...) are printed on the wire at the PCM and are given in the Circuit column. Wire colors are abbreviated as in the source (BLK black, BRN brown, RED, GRN green, YEL yellow, BLU blue, VIO violet, WHT white, GRY grey, ORG orange, PNK pink, TAN; DK = dark). In-line connectors are named as printed (XY220A, XY221A, XY3000A, XY4000A, XY4300A, XY9030A, I6602A). Where the colour changes at an in-line connector the colour at the component is given in parentheses. Unlisted pins are not connected in this diagram.

## C1 — chassis side connector (96-pin)

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| 23 | F942 | PNK/GRN | FSD IGN SW OUTPUT | PDC C3 pin 28, fuse 78 (10 A), hot with run/start relay energized |
| 24 | X479 | BRN/DK GRN | CRANKSHAFT PULSE SIG (-) | Sound systems |
| 29 | X478 | BRN/GRN | CRANKSHAFT PULSE SIG (+) | Sound systems |
| 33 | D28 | YEL | CAN C (-) | Computer data lines system |
| 42 | K914 | BRN/WHT | SENS GND | SP1846: A/C pressure transducer pin 3 (SENS GND); evap system monitor switch pin 1 (SENS GND) via XY3000A pin 1 |
| 44 | C18 | BLU/BRN | A/C PRESS SIG | A/C pressure transducer pin 2 |
| 46 | K806 | DK BLU/BRN | START STOP HOOD AJAR SW SIG | Door locks system |
| 48 | N8 | DK BLU/PNK | 5V SPLY | Fuel tank pressure sensor pin C (5V SPLY) via XY3000A pin 6 / I6602A pin H (BRN/YEL at sensor) |
| 52 | Z909 | BLK | GND | Ground G909B |
| 53 | Z909 | BLK | GND | Ground G909B |
| 54 | N10 | DK BLU/WHT | SENS GND | Fuel tank pressure sensor pin A (SENS GND) via XY3000A pin 30 / I6602A pin F (BRN/TAN at sensor) |
| 57 | D27 | TAN/WHT | CAN C (+) | Computer data lines system |
| 67 | K400 | BRN/VIO | APP SENS 2 GND | Accelerator pedal position sensor pin 4 |
| 68 | K167 | BRN/YEL | APP SENS 1 GND | Accelerator pedal position sensor pin 3 |
| 69 | K854 | VIO/BRN | 5V SPLY | SP804: accelerator pedal position sensor pin 6 (5V SPLY); A/C pressure transducer pin 1 (5V SPLY) |
| 70 | K108 | VIO/GRY | SOL SNS | Evap system monitor switch pin 2 via XY3000A pin 23 |
| 72 | Z909 | BLK | GND | Ground G909B |
| 73 | N9 | DK BLU | FUEL PUMP CTRL | Fuel pump relay coil terminal 86 (PDC C3 pin 25) |
| 74 | F342 | BRN/WHT | ASD CTRL OUTPUT | SP102 (ASD relay output via fuse 64, 25 A) |
| 75 | F342 | BRN/WHT | ASD CTRL OUTPUT | SP102 |
| 76 | F342 | BRN/WHT | ASD CTRL OUTPUT | SP102 |
| 77 | T110 | DK GRN/YEL | VCM PMP RLY CTRL | Vacuum pump relay coil terminal 85 (PDC C7 pin 10) via XY3000A pin 5 and XY4000A pin 11 |
| 78 | N112 | DK BLU/ORG | RAD FAN RLY CTRL | Cooling fans system |
| 79 | C13 | BLU/ORG | A/C CLUTCH CTRL | Air conditioning system |
| 80 | K51 | BRN/WHT | ASD CTRL O/P | Auto shut down relay coil terminal 86 (PDC pin 4) |
| 81 | T752 | DK GRN/ORG | STARTER RLY CTRL | Starting/charging system |
| 82 | K175 (or N201) | BRN/BLU (or DK BLU/GRN) | LOW SPEED RAD FAN CTRL / RAD FAN CTRL | Cooling fans system |
| 88 | N7 | DK BLU/ORG | FUEL TANK PRESS SIG | Fuel tank pressure sensor pin B (FUEL TANK PRESS SIG) via XY3000A pin 10 / I6602A pin G |
| 91 | K29 | WHT/BRN | APP SIG 2 | Accelerator pedal position sensor pin 5 |
| 92 | K23 | BRN/WHT | APP SIG 1 | Accelerator pedal position sensor pin 2 |
| 93 | K852 | GRY/BLU | 5V SPLY | Accelerator pedal position sensor pin 1 |
| 94 | K52 | DK BLU/WHT | EVAP PRG CTRL | Evap/purge solenoid pin 1 via XY9030A pin 10 |
| 95 | K501 | BRN | COOLANT BYPASS VLV CTRL | Cooling fans system |
| 96 | A209 | RED | FUSED B (+) | PDC C3 pin 3, fuse 22 (20 A), hot at all times |

Pin 80 is printed "ASD CTRL O/P" at the PCM but is wired to the auto shut down relay coil, so it is the relay control; the switched ASD feed returns on pins 74-76.

Pin 82 carries two printed alternatives: circuit K175 "(OR N201)" and BRN/BLU "(OR DK BLU/GRN)", with the two function texts "LOW SPEED RAD FAN CTRL" and "RAD FAN CTRL" and the note markers 1 (LIGHT DUTY) and 2 (HEAVY DUTY). The markers are drawn inside the module below the two texts (marker 1 in line with "LOW SPEED RAD FAN CTRL", marker 2 in line with "RAD FAN CTRL"); the drawing does not state unambiguously which function, circuit and colour belongs to which duty rating.

Component locations (diagram pages 4-5): power distribution center assembly — right side of engine compartment; A/C pressure transducer — left front of engine compartment; fuel tank pressure sensor — on fuel tank; accelerator pedal position sensor — top of accelerator pedal assembly; evap system monitor switch — on evaporative emission canister assembly; evap/purge solenoid — top right side of engine; vacuum pump — top center front of engine; SP102, SP804 — right front of engine compartment; SP1846 — right side of engine compartment, in headlamp and dash harness; G909B — right front of engine compartment.

Accelerator pedal position sensor pinout: 1 5V SPLY (GRY/BLU), 2 APP SIG 1 (BRN/WHT), 3 APP SENS GND 1 (BRN/YEL), 4 APP SENS GND 2 (BRN/VIO), 5 APP SIG 2 (WHT/BRN), 6 5V SPLY (VIO/BRN). Fuel tank pressure sensor: A SENS GND (BRN/TAN), B FUEL TANK PRESS SIG (DK BLU/ORG), C 5V SPLY (BRN/YEL). A/C pressure transducer: 1 5V SPLY (VIO/BRN), 2 A/C PRES SIG (BLU/BRN), 3 SENS GND (BRN/WHT). Evap system monitor switch: 1 SENS GND (BRN/WHT), 2 SOL SNS (VIO/GRY). Evap/purge solenoid: 1 EVAP PRG CTRL (DK BLU/WHT), 2 GND (BLK to G903A).

## C2 — engine side connector (96-pin)

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| 1 | K534 | GRY/YEL | VVL SOL 2/2 CTRL | VVL solenoid 2/2 pin 1 via XY221A pin 19 |
| 3 | K932 | DK BLU/BLU | EGR TEMP SENS SIG | EGR temperature sensor pin 2 (EGR TEMP SENS SIG) |
| 4 | G60 | VIO/YEL | OIL PRESS SIG | Oil pressure sensor pin 1 (OIL PRESS SIG) via XY220A pin 1 (VIO at sensor) |
| 6 | K532 | VIO/GRY | VVL SOL 1/2 CTRL | VVL solenoid 1/2 pin 1 via XY221A pin 17 |
| 8 | K11 | BRN/YEL | INJ 1 CTRL | Fuel injector 1 pin 1 via XY221A pin 15 |
| 9 | K12 | BRN/DK BLU | INJ 2 CTRL | Fuel injector 2 pin 1 via XY221A pin 22 |
| 10 | K13 | BRN/BLU | INJ 3 CTRL | Fuel injector 3 pin 1 via XY221A pin 9 |
| 11 | K14 | BRN/TAN | INJ 4 CTRL | Fuel injector 4 pin 1 via XY221A pin 23 |
| 12 | K2 | VIO/ORG | ECT SIG | Engine coolant temperature sensor pin 1 |
| 13 | K242 | BRN/WHT | KS 2 SIG | Knock sensor 2 pin 1 via XY220A pin 5 |
| 14 | K42 | DK BLU/YEL | KS 1 SIG | Knock sensor 1 pin 1 via XY220A pin 3 |
| 19 | K141 | DK BLU/YEL | O2 1/2 SIG | Oxygen sensor 1/2 pin 4 |
| 20 | K904 | DK BLU/DK GRN | DNSTRM O2 RTN | SP2191: oxygen sensor 1/2 pin 3 and oxygen sensor 2/2 pin 3 |
| 21 | K243 | BRN | 2/2 SIG | Oxygen sensor 2/2 pin 4 |
| 22 | K276 | DK BLU/WHT | VVT EXT 1/2 CTRL | Camshaft position solenoid 1/2 pin 1 via XY221A pin 11 |
| 23 | K76 | BRN/WHT | VVT INT 1/1 CTRL | Camshaft position solenoid 1/1 pin 1 (VVT INTAKE 1/1 CTRL) via XY221A pin 13 |
| 24 | K99 | BRN/GRN | O2 1/1 HTR CTRL | Oxygen sensor 1/1 pin 1 |
| 25 | K533 | GRY | VVL SOL 2/1 CTRL | VVL solenoid 2/1 pin 1 via XY221A pin 18 |
| 29 | T762 | DK GRN | PCR RLY CTRL | Starting/charging system |
| 31 | K531 | VIO | VVL SOL 1/1 CTRL | VVL solenoid 1/1 pin 1 via XY221A pin 16 |
| 32 | K20 | BRN/GRY | GEN FLD CTRL | Starting/charging system |
| 33 | K447 | TAN/YEL | ETC MTR (+) | Throttle body pin 1 |
| 34 | K448 | TAN/ORG | ETC MTR (-) | Throttle body pin 2 |
| 35 | A804 | RED/VIO | GEN SNS | Starting/charging system |
| 37 | K924 | WHT/BRN | KS 2 RTN | Knock sensor 2 pin 2 via XY220A pin 7 (WHT at sensor) |
| 38 | K942 | BRN/GRN | KS 1 RTN | Knock sensor 1 pin 2 via XY220A pin 8 |
| 39 | K41 | DK BLU/BLU | O2 1/1 SIG | Oxygen sensor 1/1 pin 4 |
| 40 | K902 | BRN/DK GRN | UPSTRM O2 RTN | SP2190: oxygen sensor 1/1 pin 3 and oxygen sensor 2/1 pin 3 |
| 41 | K43 | DK BLU/GRN | O2 2/1 SIG | Oxygen sensor 2/1 pin 4 |
| 43 | G224 | VIO/YEL | EOT SIG | Oil temperature sensor pin 1 via XY221A pin 29 (VIO/BRN at sensor) |
| 44 | K21 | DK BLU/GRN | IAT SIG | Intake air temperature sensor pin 1 |
| 45 | K1 | VIO/BRN | MAP SIG | Manifold absolute pressure sensor pin 1 |
| 48 | K299 | BRN/WHT | HTR CTRL SPLY | Oxygen sensor 1/2 pin 1 (HTR CTRL SPLY) |
| 49 | K18 | DK BLU/ORG | COIL 3 CTRL | Ignition coil 3 pin 1 via XY221A pin 3 |
| 50 | K17 | DK BLU/TAN | COIL 2 CTRL | Ignition coil 2 pin 1 via XY221A pin 2 |
| 51 | K19 | DK BLU/DK GRN | COIL CTRL 1 | Ignition coil 1 pin 1 via XY221A pin 1 |
| 55 | K682 | DK BLU/WHT | EGR CTRL 1 | EGR valve assembly pin 5 |
| 56 | K684 | DK BLU/YEL | EGR CTRL 2 | EGR valve assembly pin 4 |
| 57 | K683 | DK BLU/GRY | EGR SIG | EGR valve assembly pin 2 |
| 61 | K445 | DK BLU/DK GRN | SENS SIG 2/2 | Camshaft position sensor 2 pin 4 via XY221A pin 27 |
| 62 | K441 | DK BLU/BRN | SENS SIG 1/2 | Camshaft position sensor 1 pin 1 via XY221A pin 31 |
| 63 | K444 | DK BLU/TAN | SENS SIG 2/1 | Camshaft position sensor 2 pin 1 via XY221A pin 26 |
| 65 | K922 | BRN/DK BLU | TP SENS RTN | Throttle body pin 6 |
| 66 | K900 | DK BLU/DK GRN | SENS GND | SP2186: camshaft position sensor 1 pin 3 (XY221A pin 21), camshaft position sensor 2 pin 3 (XY221A pin 33), MAP sensor pin 2, EGR temperature sensor pin 1, ECT sensor pin 2, oil temperature sensor pin 2 (XY221A pin 28, BRN/WHT at sensor), oil pressure sensor pin 2 (XY220A pin 6, BLK/GRY at sensor), EGR valve assembly pin 1 |
| 67 | F855 | PNK/YEL | 5V SPLY | SP2176: crankshaft position sensor pin 3, throttle body pin 4, oil pressure sensor pin 3 (XY220A pin 4, BRN/ORG at sensor) |
| 68 | K915 | BRN/WHT | SENS GND | SP305: intake air temperature sensor pin 2; hood ajar switch (w/ start/stop) pin 2 (SENS GND) via XY9030A pin 22 |
| 72 | K199 | BRN/VIO | HTR CTRL | Oxygen sensor 2/1 pin 1 |
| 73 | K15 | DK BLU/GRY | COIL 4 CTRL | Ignition coil 4 pin 1 via XY221A pin 5 |
| 74 | K16 | DK BLU/YEL | COIL 5 CTRL | Ignition coil 5 pin 1 via XY221A pin 6 |
| 75 | K10 | DK BLU | COIL 6 CTRL | Ignition coil 6 pin 1 via XY221A pin 7 |
| 79 | K38 | BRN/ORG | INJ 5 CTRL | Fuel injector 5 pin 1 via XY221A pin 10 |
| 80 | K58 | BRN/VIO | INJ 6 CTRL | Fuel injector 6 pin 1 via XY221A pin 20 |
| 83 | T753 | DK GRN/YEL | IGN CRANK SNS | Starting/charging system |
| 85 | K44 | DK BLU/GRY | SENS SIG 1/1 | Camshaft position sensor 1 pin 4 via XY221A pin 30 |
| 86 | K24 | BRN/BLU | CKP SIG | Crankshaft position sensor pin 2 |
| 87 | F856 | YEL/PNK (or BRN/YEL) | 5 VOLT SPLY | SP2470: camshaft position sensor 1 pin 2 (XY221A pin 24, BRN/YEL at sensor), camshaft position sensor 2 pin 2 (XY221A pin 34, BRN/YEL at sensor), MAP sensor pin 3, EGR valve assembly pin 3 |
| 88 | K925 | DK BLU/GRY | CKP GND | Crankshaft position sensor pin 1 |
| 89 | K22 | BRN/ORG | TP 1 SIG | Throttle body pin 5 |
| 90 | K122 | BRN/DK GRN | TP 2 SIG | Throttle body pin 3 |
| 93 | G62 | VIO/YEL | OIL PRESS SOL CTRL | Oil pump solenoid pin 1 |
| 94 | K78 | BRN | VVT INT 2/1 CTRL | Camshaft position solenoid 2/1 pin 1 (VVT INTAKE 2/1 CTRL) via XY221A pin 14 |
| 95 | K277 | DK BLU | VVT EXT 2/2 CTRL | Camshaft position solenoid 2/2 pin 1 via XY221A pin 12 |
| 96 | K399 | BRN/GRY | HTR CTRL | Oxygen sensor 2/2 pin 1 |

The oxygen sensor heater pins 48, 72 and 96 are printed "HTR CTRL SPLY" or "HTR CTRL" without a sensor number; the sensor is identified by the wire traced. The colour alternative "(OR BRN/YEL)" for circuit F856 is printed at PCM pin 87 and on the wire between SP2470 and XY221A pin 24.

Component locations (diagram pages 1-3): knock sensor 2 — under intake manifold, in right cylinder head; knock sensor 1 — under intake manifold, in left cylinder head; EGR temperature sensor — right side of engine; oxygen sensor 1/1 — in right exhaust, upstream of catalytic converter; oxygen sensor 2/1 — in left exhaust, upstream; oxygen sensor 1/2 — in right exhaust, downstream; oxygen sensor 2/2 — in left exhaust, downstream; VVL solenoids 2/2, 1/2, 1/1, 2/1 — no location printed; camshaft position solenoids 1/2 and 1/1 — front of right cylinder bank; camshaft position solenoids 2/1 and 2/2 — front of left cylinder bank; oil pump solenoid — lower right of front of engine; oil pressure sensor — on oil filter bracket; EGR valve assembly — right side of engine; crankshaft position sensor — right side of engine block; camshaft position sensor 2 — rear of left cylinder head; camshaft position sensor 1 — rear of right cylinder head; MAP sensor — right rear of engine; IAT sensor — right rear of engine; ECT sensor — front of left cylinder head; oil temperature sensor — top center rear of engine; throttle body — right rear of engine; hood ajar switch (w/ start/stop) — center front of engine compartment; ignition coils 6, 4, 2 — top of left cylinder bank; ignition coils 5, 3, 1 — top of right cylinder bank; fuel injectors 6, 4, 2 — top of left cylinder bank; fuel injectors 5, 3, 1 — top of right cylinder bank. Splices: SP2191 — top of right cylinder bank, in engine harness; SP2190 — rear of right cylinder bank, in engine harness; SP2186, SP2470, SP2176 — right front of engine compartment, in engine harness; SP305 — left front of engine compartment; S002A, S004A — no location printed.

Two ignition capacitors are drawn. "Ignition capacitor 2" is printed "(rear of right cylinder bank)" and is wired to S004A, the splice that feeds the left-bank coils and injectors (6, 4, 2). "Ignition capacitor" (no number) is printed "(rear of left cylinder bank)" and is wired to S002A, the splice that feeds the right-bank coils and injectors (5, 3, 1). The locations are given here as printed.

Sensor and actuator pinouts as printed: CMP sensor 1 — 1 SENS SIG 1/2 (DK BLU/BRN), 2 5V SPLY (BRN/YEL), 3 SENS GND (DK BLU/DK GRN), 4 SENS SIG 1/1 (DK BLU/GRY). CMP sensor 2 — 1 SENS SIG 2/1 (DK BLU/TAN), 2 5V SPLY (BRN/YEL), 3 SENS GND (DK BLU/DK GRN), 4 SENS SIG 2/2 (DK BLU/DK GRN). CKP sensor — 1 CKP GND (DK BLU/GRY), 2 CKP SIG (BRN/BLU), 3 5V SPLY (PNK/YEL). MAP — 1 MAP SIG (VIO/BRN), 2 SENS GND (DK BLU/DK GRN), 3 5V SPLY (YEL/PNK). ECT — 1 ECT SIG (VIO/ORG), 2 SENS GND (DK BLU/DK GRN). EOT — 1 EOT SIG (VIO/BRN), 2 SENS GND (BRN/WHT). IAT — 1 IAT SIG (DK BLU/GRN), 2 SENS GND (BRN/WHT). EGR temperature sensor — 1 SENS GND (DK BLU/DK GRN), 2 EGR TEMP SENS SIG (DK BLU/BLU). Oil pressure sensor — 1 OIL PRESS SIG (VIO), 2 SENS GND (BLK/GRY), 3 5V SPLY (BRN/ORG). EGR valve assembly — 1 SENS GND (DK BLU/DK GRN), 2 EGR SIG (DK BLU/GRY), 3 5 VOLT SPLY (YEL/PNK), 4 EGR CTRL 2 (DK BLU/YEL), 5 EGR CTRL 1 (DK BLU/WHT). Knock sensor 2 — 1 (BRN/WHT), 2 (WHT). Knock sensor 1 — 1 (DK BLU/YEL), 2 (BRN/GRN). Throttle body — 1 ETC MTR (+) (TAN/YEL), 2 ETC MTR (-) (TAN/ORG), 3 TP 2 SIG (BRN/DK GRN), 4 5V SPLY (PNK/YEL), 5 TP 1 SIG (BRN/ORG), 6 TP SENS RTN (BRN/DK BLU). Upstream O2 sensors (1/1, 2/1) — 1 HTR CTRL, 2 GND (BLK to G903A), 3 O2 RTN (UPSTRM) (BRN/DK GRN), 4 SIG. Downstream O2 sensors (1/2, 2/2) — 1 HTR CTRL, 2 GND (BLK to G903A), 3 DNSTRM O2 RTN (DK BLU/DK GRN), 4 SIG. VVL solenoids — 1 VVL SOL CTRL, 2 GND (BLK; 2/1 and 2/2 to G914A, 1/1 and 1/2 to G927A). Camshaft position solenoids — 1 control, 2 GND (BLK; 1/2 and 1/1 to G927A, 2/1 and 2/2 to G914A). Oil pump solenoid — 1 OIL PRESS SOL CTRL (VIO/YEL), 2 GND (BLK to G903A). Hood ajar switch (w/ start/stop) — 2 SENS GND (BRN/WHT); no other terminal is drawn. Injectors — 1 PCM driver, 2 ASD feed (BRN/WHT). Coils — 1 COIL x CTRL (PCM driver), 2 FSD ASD RLY O/P (BRN/WHT), 3 GND (BLK; coils 6, 4, 2 to G914A, coils 5, 3, 1 to G927A). Ignition capacitors — 1 (BRN/WHT), case to ground.

## Power supply / relays (diagram page 4)

Power distribution center assembly, right side of engine compartment. The PDC output terminals are drawn in dashed connector groups: 4, 5, 7 and 25 under the label C3; 17 under C5; 28 under C3; 10 under C7; 22 and 3 under C3.

- **Auto shut down relay** — terminals 85 and 30 hot at all times; terminal 87 feeds fuse 63 (20 A) and fuse 64 (25 A). Fuse 63 -> PDC pin 5 (BRN/YEL) -> XY9030A pin 3 -> XY221A pin 4 (BRN/WHT on the engine side) -> S002A (right bank), which is joined to S004A (left bank) by a BRN/WHT wire. S002A feeds ignition coils 5, 3, 1 pin 2, fuel injectors 5, 3, 1 pin 2 and the unnumbered ignition capacitor; S004A feeds ignition coils 6, 4, 2 pin 2, fuel injectors 6, 4, 2 pin 2 and ignition capacitor 2. Fuse 64 -> PDC pin 7 (BRN/WHT, F342 at the PCM) -> SP102 -> PCM C1-74/75/76 (ASD CTRL OUTPUT); SP102 also has a BRN/WHT branch to XY9030A pin 2 marked "(NOT USED)". Coil terminal 86 -> PDC pin 4 (BRN/WHT, K51) -> PCM C1-80.
- **Fuel pump relay** — terminal 30 hot at all times; terminal 87 -> fuse 70 (20 A) -> PDC C5 pin 17 (DK BLU/ORG) -> XY4300A pin 4 -> I6602A pin E -> fuel pump module pin 4 (FUEL PUMP CTRL O/P, circuit N1). Coil terminal 85 hot with run/start relay energized; coil terminal 86 -> PDC C3 pin 25 (DK BLU, N9) -> PCM C1-73.
- **Vacuum pump relay** — terminal 30 hot at all times; terminal 87 -> fuse 9 (30 A) -> PDC pin 22 (DK GRN/VIO) -> XY9030A pin 6 -> vacuum pump pin 1 (VACUUM PUMP RLY O/P; pump pin 2 GND, BLK, via XY9030A pin 8 and SP201, marked "(W/ AIR SUSPENSION)", to G906A). Coil terminal 86 hot with run/start relay energized; coil terminal 85 -> PDC C7 pin 10 (DK GRN/YEL, T110) -> XY4000A pin 11 -> XY3000A pin 5 -> PCM C1-77.
- **Fuse 78 (10 A)**, hot with run/start relay energized -> PDC C3 pin 28 (PNK/GRN, F942) -> PCM C1-23 (FSD IGN SW OUTPUT). The run/start relay itself is not drawn.
- **Fuse 22 (20 A)**, hot at all times -> PDC C3 pin 3 (RED, A209) -> PCM C1-96 (FUSED B (+)).

Grounds: G903A — right front of engine compartment (all four O2 sensor GND pins, oil pump solenoid, evap/purge solenoid pin 2); G909B — right front of engine compartment (PCM C1-52/53/72); G914A — top left side of engine (VVL solenoids 2/1 and 2/2, camshaft position solenoids 2/1 and 2/2, ignition coils 6, 4, 2); G927A — top right side of engine (VVL solenoids 1/1 and 1/2, camshaft position solenoids 1/2 and 1/1, ignition coils 5, 3, 1); G906A — right front of engine compartment (vacuum pump); G917A — base of left "C" pillar (fuel pump module pin 1 GND, circuit Z917, via I6602A pin A).

Other modules on the same diagram (not PCM pins): body control module (right end of dash) connector C5 pins 26 CAN C (-) (YEL, D46) and 25 CAN C (+) (BRN, D45) to the computer data lines system, 15 FUEL LVL SIG 2 (DK BLU/GRY, N5) via XY4000A pin 14 / I6602A pin D to fuel level sensor pin 3, 16 FUEL LVL SENS RTN (BLK, G109) via XY4000A pin 1 / I6602A pin B to S01A (under center console; fuel pump module pin 2 and fuel level sensor pin 2, BLK/WHT), 17 FUEL LVL SENS SIG (DK BLU/WHT, N4) via XY4000A pin 13 / I6602A pin C to fuel pump module pin 3. The fuel level sensor (in fuel tank) and fuel pump module (top left side of fuel tank) report to the BCM, not the PCM.
