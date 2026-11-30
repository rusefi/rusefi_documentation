# 2017 Dodge Grand Caravan V6-3.6L — PCM pinout

Transcribed from [2017-Dodge-or-Ram-Truck-Grand-Caravan-3.6-v6-ECU.pdf](2017-Dodge-or-Ram-Truck-Grand-Caravan-3.6-v6-ECU.pdf) (ALLDATA "Engine Controls" wiring diagram, Powertrain Management, Electrical - Interactive Color (Non OE), diagram pages 1-6 = PDF pages 2-7, sheets 535413-535418; PDF page 1 carries only the vehicle heading, and each "Page n of 6" caption is printed below the preceding diagram). The vehicle printed in the PDF, "2017 Dodge or Ram Truck Grand Caravan V6-3.6L", agrees with the file name, and the drawing is a V6: six fuel injectors, six ignition coils, intake and exhaust camshaft position (VVT) solenoids on both banks and two camshaft position sensors with two signals each. No VVL solenoids, EGR valve or EGR temperature sensor are drawn. The same module drives the automatic transaxle, so the transmission solenoid/pressure switch assembly, the speed sensors and the shift lever are on this diagram.

Powertrain Control Module (PCM), located lower left front of engine compartment. Two connectors, C1 and C2, each drawn with terminals 1-96. Each connector is split over two sheets: C2 pins 1-70 on diagram page 1, C2 pins 71-96 and C1 pins 71-96 on diagram page 3, C1 pins 1-70 on diagram page 6. Wires run from sheet to sheet through numbered continuation lines at the sheet edges; the "Connects to" column gives the far end after following them.

Connectors covered:

| Connector | Pins | Role |
|-----------|------|------|
| C1 | 96 | Chassis and transaxle side: power/ignition feeds, grounds, CAN C, APP sensor, fuel tank pressure, brake and speed control switches, relay controls (ASD, fuel pump, vacuum pump, starter, A/C clutch, transmission control), purge, transmission solenoids, pressure switches and speed sensors |
| C2 | 96 | Engine side: injectors, coils, VVT and oil pump solenoids, crank/cam, knock, MAP/ECT/IAT/EOT/oil pressure, O2 sensors and heaters, electronic throttle, generator |

Chrysler circuit codes (K11, F342, D65, ...) are printed on the wire at the PCM and are given in the Circuit column. Wire colors are abbreviated as in the source (BLK black, BRN brown, RED, GRN green, YEL yellow, BLU blue, VIO violet, WHT white, GRY grey, ORG orange, PNK pink, TAN; DK = dark, LT = light). In-line connectors are named as printed (I9000A, I9200A, I201A, I300B, I301, I500A). Where the colour changes at an in-line connector the colour at the component is given in parentheses. Unlisted pins are not connected in this diagram.

## C1 — chassis and transaxle side connector (96-pin)

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| 1 | T20 | DK GRN/WHT | L/R CTRL | Transmission solenoid/pressure switch assembly pin 2 |
| 2 | T82 | DK GRN/ORG | DC CTRL | Transmission solenoid/pressure switch assembly pin 20 |
| 3 | T80 | DK GRN/YEL | LC CTRL | Transmission solenoid/pressure switch assembly pin 17 |
| 4 | T59 | YEL/BLU | UD CTRL | Transmission solenoid/pressure switch assembly pin 7 |
| 5 | T60 | YEL/GRY | OD CTRL | Transmission solenoid/pressure switch assembly pin 19 |
| 6 | T19 | YEL/DK BLU | 2-4 CTRL | Transmission solenoid/pressure switch assembly pin 21 |
| 7 | T15 | YEL/BRN | TRANS CTRL | TIPM C1 pin 10: transmission control relay coil terminal 86 and circuit board "TRANS CTRL" |
| 8 | T85 | DK GRN/GRN | TRANS SPD SIG | Transfer speed sensor pin 1 |
| 9 | T13 | DK GRN/VIO | SPD SENS GND | S131: transfer speed sensor pin 2, input speed sensor pin 2, output speed sensor pin 2 |
| 10 | T52 | DK GRN/WHT | INPUT SPD SIG | Input speed sensor pin 1 |
| 11 | T14 | DK GRN/BRN | OUT SPD SIG | Output speed sensor pin 1 |
| 14 | T47 | YEL/DK GRN | 2-4 PRESS SIG | Transmission solenoid/pressure switch assembly pin 14 |
| 16 | T5 | DK GRN/YEL | ASTK UP SIG | Shift lever assembly pin 4 (ASTK UP SIG) via I201A pin 19 and I301 pin 25 |
| 17 | B16 | YEL/DK BLU | BRK SIG 2 | Via I201A pin 5 the wire is drawn to transmission solenoid/pressure switch assembly pin 5 (TRS T41 SIG, T41, YEL/DK BLU) — see note below |
| 18 | T42 | DK GRN/YEL | TRS T42 SIG | Transmission solenoid/pressure switch assembly pin 8 |
| 19 | T54 | DK GRN/ORG | TRANS TEMP SIG | Transmission solenoid/pressure switch assembly pin 22 |
| 20 | T38 | YEL/BRN | LINE PRESS SIG | Transmission solenoid/pressure switch assembly pin 6 |
| 23 | F202 | PNK/GRY | IGN RUN/START | TIPM C2 pin 22, fuse M33 (10 A), hot with run/start relay energized |
| 24 | N7 | DK BLU/ORG | FUEL TNK PRESS SIG | Fuel tank pressure sensor pin 2 (FUEL TANK PRESS SIG) via I201A pin 14 (DK BLU/WHT at sensor) |
| 25 | T16 | YEL/ORG | TRANS/CTRL O/P | S161: TIPM C2 pin 26 (transmission control relay output), transmission solenoid/pressure switch assembly pin 10 (TRANS CTRL O/P) |
| 26 | T16 | YEL/ORG | TRANS CTRL O/P | S161 |
| 27 | T16 | YEL/ORG | TRANS CTRL O/P | S161 |
| 28 | T84 | DK GRN/TAN | EMCC CTRL | Transmission solenoid/pressure switch assembly pin 3 |
| 29 | T118 | DK GRN | LP VFS CTRL | Transmission solenoid/pressure switch assembly pin 12 |
| 33 | D64 | WHT/BLU | CAN C (-) | Computer data lines system |
| 34 | T83 | DK GRN/GRY | DC PRESS SIG | Transmission solenoid/pressure switch assembly pin 15 |
| 35 | T50 | YEL/TAN | L/R PRESS SIG | Transmission solenoid/pressure switch assembly pin 16 |
| 36 | T9 | DK GRN | OD PRESS SIG | Transmission solenoid/pressure switch assembly pin 11 |
| 37 | T81 | DK GRN/BLU | LC PRESS SIG | Transmission solenoid/pressure switch assembly pin 18 |
| 38 | T1 | DK GRN/BLU | TRS T1 SIG | Transmission solenoid/pressure switch assembly pin 13 |
| 39 | T44 | YEL/DK GRN | ASTK DN SIG | Shift lever assembly pin 5 (ASTK DN SIG) via I201A pin 18 and I301 pin 24 |
| 40 | T3 | DK GRN/DK BLU | TRS T3 SIG | Transmission solenoid/pressure switch assembly pin 9 |
| 41 | B15 | DK GRN/WHT | BRK SIG 1 | Stop lamp switch pin 1 (BRK SIG 1) via I201A pin 16 |
| 43 | V937 | VIO/BRN | S/C SW GND | Steering control module pin 5 (S/C SW GND) via I201A pin 10 and I300B pin 21 |
| 45 | K70 | DK BLU/BRN | EVAP PRG SOL SIG | Evap/purge solenoid pin 2 |
| 47 | F1 | PNK/WHT | IGN RUN/STAT CTRL | TIPM C1 pin 49 (circuit board IGN OFF/RUN/START) |
| 48 | K859 | BRN/DK BLU | 5V SPLY | Fuel tank pressure sensor pin 3 (5V SPLY) via I201A pin 15 |
| 52 | Z916 | BLK | GND | Ground G816A |
| 53 | Z916 | BLK | GND | Ground G816A |
| 54 | K917 | BRN/TAN | SENS GND | Fuel tank pressure sensor pin 1 (SENS GND) via I201A pin 13 |
| 57 | D65 | WHT/GRN | CAN C (+) | Computer data lines system |
| 67 | K400 | BRN/YEL | APP 2 SENS GND | Accelerator pedal position sensor pin 4 via I201A pin 7 (BRN/VIO at sensor) |
| 68 | K167 | BRN/YEL | APP 1 SENS GND | Accelerator pedal position sensor pin 3 via I201A pin 4 (BRN/DK GRN at sensor) |
| 69 | K854 | VIO/BRN | 5V SPLY | Accelerator pedal position sensor pin 6 via I201A pin 6 (VIO/GRY at sensor) |
| 70 | K107 | VIO/WHT | ESM SIG | Evap system monitor switch pin 2 (ESM SIG) via I201A pin 12 |
| 72 | Z916 | BLK | GND | Ground G816A |
| 74 | F342 | BRN/WHT | ASD CTRL OUT | S342 in body harness (ASD relay output via fuse M19, 25 A) |
| 75 | F342 | BRN/WHT | ASD CTRL OUT | S342 in body harness |
| 76 | F342 | BRN/WHT | ASD CTRL OUT | S342 in body harness |
| 77 | T110 | DK GRN/YEL | VCM PUMP RLY CTRL | Vacuum pump relay pin 5 (VACUUM PMP RLY CTRL) |
| 79 | C13 | BLU/ORG | A/C CLUTCH CTRL | TIPM pin 6 (circuit board A/C CLUTCH CONTROL) |
| 80 | K51 | BRN/WHT | ASD RLY CTRL | TIPM pin 14: auto shut down relay coil terminal 86 |
| 81 | T752 | DK GRN/ORG | STARTER RLY CTRL | Starting/charging system |
| 84 | K31 | BRN | FUEL PMP CTRL | TIPM pin 40 (circuit board FUEL PMP CTRL, which drives fuel pump relay coil terminal 85) |
| 87 | T41 | BLU/DK GRN | TRS T41 SIG | The wire is drawn to stop lamp switch pin 3 (BRK SIG 2) — see note below |
| 89 | V37 | VIO | S/C SIG 1 | Steering control module pin 6 (S/C SIG 1) via I201A pin 11 and I300B pin 23 |
| 90 | V38 | VIO/ORG | S/C SIG 2 | Steering control module pin 4 (S/C SIG 2) via I201A pin 9 and I300B pin 22 |
| 91 | K29 | WHT/BRN | APP 2 SIG | Accelerator pedal position sensor pin 5 via I201A pin 8 |
| 92 | K23 | BRN/WHT | APP 1 SIG | Accelerator pedal position sensor pin 2 via I201A pin 3 (BRN/GRY at sensor) |
| 93 | K852 | BRN/ORG | 5V SPLY | Accelerator pedal position sensor pin 1 via I201A pin 2 |
| 94 | K52 | DK BLU/WHT | EVAP PRG CTRL | Evap/purge solenoid pin 1 |
| 96 | A209 | RED | FUSED B (+) | TIPM C2 pin 9, fuse M28 (10 A), hot at all times |

Pins 17 and 87 are drawn crossed. Pin 17 is printed BRK SIG 2 (circuit B16, YEL/DK BLU), but its wire runs through I201A pin 5 and the sheet continuation to pin 5 of the transmission solenoid/pressure switch assembly, which is printed TRS T41 SIG, circuit T41, YEL/DK BLU. Pin 87 is printed TRS T41 SIG (circuit T41, BLU/DK GRN), but its wire runs to stop lamp switch pin 3, printed BRK SIG 2, BLU/DK GRN. The colours are consistent along each wire as drawn; the function and circuit labels at the two PCM pins do not match the components the wires reach.

Pin 25 is printed "TRANS/CTRL O/P" and pins 26 and 27 "TRANS CTRL O/P"; pin 47 is printed "IGN RUN/STAT CTRL".

Component locations (diagram pages 3-6): totally integrated power module (TIPM) — left side of engine compartment; transmission solenoid/pressure switch assembly — left side of transmission; output speed sensor — right side of transaxle; input speed sensor — right side of transaxle; transfer speed sensor — right rear of transaxle; accelerator pedal position sensor — top of accelerator pedal assembly; fuel tank pressure sensor — left of fuel tank, on fuel line; evap system monitor switch — on evap canister; evap/purge solenoid — right rear of engine compartment; stop lamp switch — top of brake pedal; steering control module — on steering column; vacuum pump relay — left side of engine compartment; vacuum pump — rear of engine; WIN wireless ignition node — at ignition switch assembly; S131 — engine harness, left side of engine compartment; S161 — engine harness, rear of transmission; S342 (the splice on the C1 side) — in body harness; G816A — left side of transmission. No location is printed for the shift lever assembly.

Component pinouts as printed:

- Accelerator pedal position sensor — 1 5V SPLY (BRN/ORG), 2 APP 1 SIG (BRN/GRY), 3 APP 1 SENS GND (BRN/DK GRN), 4 APP 2 SENS GND (BRN/VIO), 5 APP 2 SIG (WHT/BRN), 6 5V SPLY (VIO/GRY).
- Fuel tank pressure sensor — 1 SENS GND (BRN/TAN), 2 FUEL TANK PRESS SIG (DK BLU/WHT), 3 5V SPLY (BRN/DK BLU).
- Evap system monitor switch — 1 GND (BLK/RED to G903A, base of right "D" pillar), 2 ESM SIG (VIO/WHT).
- Evap/purge solenoid — 1 (DK BLU/WHT, PCM C1-94), 2 (DK BLU/BRN, PCM C1-45).
- Stop lamp switch — 1 BRK SIG 1 (DK GRN/WHT), 2 GND (BLK/RED to G901A, base of left "B" pillar), 3 BRK SIG 2 (BLU/DK GRN), 4 IGN RS (PNK/GRN), 5 FUSED B (+) (GRN/RED), 6 SW OUTPUT (WHT/DK GRN, to the exterior lights system).
- Steering control module, connector C2 — 4 S/C SIG 2 (VIO/ORG, V38), 5 S/C SW GND (VIO/BRN, V937), 6 S/C SIG 1 (VIO, V37).
- Transfer speed sensor — 1 (DK GRN/GRN), 2 (DK GRN/VIO). Input speed sensor — 1 (DK GRN/WHT), 2 (DK GRN/VIO). Output speed sensor — 1 (DK GRN/BRN), 2 (DK GRN/VIO).
- Shift lever assembly — 1 BTSI UNLK CTRL (BRN/YEL), 2 TRS PARK SIG (YEL/DK BLU), 3 IGN RS (PNK/GRN), 4 ASTK UP SIG (DK GRN/YEL), 5 ASTK DN SIG (YEL/DK GRN), 6 GND (BLK to G917A, left end of dash).
- Vacuum pump relay — 1 FUSED B (+) (YEL/RED), 2 IGN SW (BRN/GRN), 4 VACUUM PMP RLY CTRL (DK GRN/GRY, to vacuum pump pin 1), 5 VACUUM PMP RLY CTRL (DK GRN/YEL, PCM C1-77). Vacuum pump — 1 VACUUM PMP RLY CTRL (DK GRN/GRY), 2 GND (BLK to G803A, rear of engine).

Transmission solenoid/pressure switch assembly (23 pins):

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| 1 | K900 | DK BLU/DK GRN | SENS GND | S167 (PCM C2-66) |
| 2 | T20 | DK GRN/WHT | L/R CTRL | PCM C1-1 |
| 3 | T84 | DK GRN/TAN | EMCC CTRL | PCM C1-28 |
| 4 | K856 | BRN/YEL | 5V SPLY | S856 (PCM C2-87) |
| 5 | T41 | YEL/DK BLU | TRS T41 SIG | Drawn to PCM C1-17 via I201A pin 5 (see note above) |
| 6 | T38 | YEL/BRN | LINE PRESS SIG | PCM C1-20 |
| 7 | T59 | YEL/BLU | UD CTRL | PCM C1-4 |
| 8 | T42 | DK GRN/YEL | TRS T42 SIG | PCM C1-18 |
| 9 | T3 | DK GRN/DK BLU | TRS T3 SIG | PCM C1-40 |
| 10 | T16 | YEL/ORG | TRANS CTRL O/P | S161 |
| 11 | T9 | DK GRN | OD PRESS SIG | PCM C1-36 |
| 12 | T118 | DK GRN | LP VFS CTRL | PCM C1-29 |
| 13 | T1 | DK GRN/BLU | TRS T1 SIG | PCM C1-38 |
| 14 | T47 | YEL/DK GRN | 2-4 PRESS SIG | PCM C1-14 |
| 15 | T83 | DK GRN/GRY | DC PRESS SIG | PCM C1-34 |
| 16 | T50 | YEL/TAN | L/R PRESS SIG | PCM C1-35 |
| 17 | T80 | DK GRN/YEL | LC CTRL | PCM C1-3 |
| 18 | T81 | DK GRN/BLU | LC PRESS SIG | PCM C1-37 |
| 19 | T60 | YEL/GRY | OD CTRL | PCM C1-5 |
| 20 | T82 | DK GRN/ORG | DC CTRL | PCM C1-2 |
| 21 | T19 | YEL/DK BLU | 2-4 CTRL | PCM C1-6 |
| 22 | T54 | DK GRN/ORG | TRANS TEMP SIG | PCM C1-19 |
| 23 | K900 | DK BLU/DK GRN | SENS GND | S167 (PCM C2-66) |

## C2 — engine side connector (96-pin)

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| 4 | G6 | VIO/GRY | OIL PRESS SIG | Oil pressure sensor pin 2 (OIL PRESS SIG) via I9200A pin 1 |
| 8 | K11 | BRN/YEL | INJ 1 CTRL | Fuel injector 1 pin 2 via I9000A pin 2 |
| 9 | K12 | BRN/DK BLU | INJ 2 CTRL | Fuel injector 2 pin 2 via I9000A pin 11 |
| 10 | K13 | BRN/BLU | INJ 3 CTRL | Fuel injector 3 pin 2 via I9000A pin 13 (BRN at injector) |
| 11 | K14 | BRN/TAN | INJ 4 CTRL | Fuel injector 4 pin 2 via I9000A pin 14 (BRN/YEL at injector) |
| 12 | K2 | VIO/ORG | ECT SIG | Engine coolant temperature sensor pin 1 |
| 13 | K242 | BRN/WHT | KS 2 SIG | Knock sensor 2 pin 1 via I9200A pin 5 |
| 14 | K42 | DK BLU/YEL | KS 1 SIG | Knock sensor 1 pin 1 via I9200A pin 3 (DK BLU/ORG at sensor) |
| 19 | K141 | DK BLU/YEL | O2 1/2 SIG | Oxygen sensor 1/2 pin 4 |
| 20 | K904 | DK BLU/DK GRN | DNSTRM O2 RTN | S904: oxygen sensor 1/2 pin 3 and oxygen sensor 2/2 pin 3 |
| 21 | K243 | BRN | O2 2/2 SIG | Oxygen sensor 2/2 pin 4 |
| 22 | K276 | DK BLU/WHT | VVT EXT CTRL | Camshaft position 1/2 solenoid pin 1 |
| 23 | K76 | BRN/WHT | VVT INTAKE CTRL | Camshaft position 1/1 solenoid pin 1 |
| 24 | K99 | BRN/YEL | O2 1/1 HTR CTRL | Oxygen sensor 1/1 pin 2 |
| 32 | K20 | BRN/GRY | GEN FIELD CTRL | Starting/charging system |
| 33 | K124 | DK BLU/GRY | ETC MTR (+) | Throttle body pin 1 |
| 34 | K126 | DK BLU/GRN | ETC MTR (-) | Throttle body pin 2 |
| 35 | A804 | RED/VIO | GEN SENS | Starting/charging system |
| 37 | K924 | WHT/BRN | KS 2 RTN | Knock sensor 2 pin 2 via I9200A pin 7 (PNK/RED at sensor) |
| 38 | K942 | PNK/GRN | KS 1 RTN | Knock sensor 1 pin 2 via I9200A pin 9 (BRN/GRN at sensor) |
| 39 | K41 | DK BLU/BLU | O2 1/1 SIG | Oxygen sensor 1/1 pin 4 |
| 40 | K902 | BRN/DK GRN | O2 RTN (UPSTREAM) | S902: oxygen sensor 1/1 pin 3 and oxygen sensor 2/1 pin 3 |
| 41 | K43 | DK BLU/GRN | O2 2/1 SIG | Oxygen sensor 2/1 pin 4 |
| 43 | G224 | VIO/YEL | EOT SIG | Oil temperature sensor pin 1 via I9200A pin 2 |
| 44 | K21 | DK BLU/GRN | IAT SIG | Intake air temperature sensor pin 1 |
| 45 | K1 | VIO/BRN | MAP SIG | Manifold absolute pressure sensor pin 1 |
| 48 | K299 | BRN | O2 1/2 HTR CTRL | Oxygen sensor 1/2 pin 2 |
| 49 | K18 | DK BLU/ORG | COIL 3 CTRL | Ignition coil 3 pin 1 via I9000A pin 6 |
| 50 | K17 | DK BLU/TAN | COIL 2 CTRL | Ignition coil 2 pin 1 via I9000A pin 5 (DK BLU/VIO at coil) |
| 51 | K19 | DK BLU/DK GRN | COIL 1 CTRL | Ignition coil 1 pin 1 via I9000A pin 7 (DK BLU/GRN at coil) |
| 61 | K445 | DK BLU/DK GRN | CMP SIG 4 | Camshaft position 2 sensor pin 4 (CMP SIG 4) |
| 62 | K441 | DK BLU | CMP SIG 2 | Camshaft position sensor pin 1 (CMP SIG 2) |
| 63 | K444 | DK BLU/BRN | CMP SIG 3 | Camshaft position 2 sensor pin 1 (CMP SIG 3) |
| 65 | K922 | BRN/DK BLU | TP SENS RTN | Throttle body pin 6 (TP RTN) |
| 66 | K900 | DK BLU/DK GRN | SENS GND | S167: IAT sensor pin 2, MAP sensor pin 2, ECT sensor pin 2, oil pressure sensor pin 3 (I9200A pin 6), oil temperature sensor pin 2 (I9200A pin 8), camshaft position sensor pin 3, camshaft position 2 sensor pin 3 (DK BLU), transmission solenoid/pressure switch assembly pins 1 and 23 |
| 67 | K855 | BRN/BLU (or BRN/ORG) | 5V SPLY | S855: crankshaft position sensor pin 3, throttle body pin 4, oil pressure sensor pin 1 (I9200A pin 4); BRN/ORG beyond the splice |
| 72 | K199 | BRN/VIO | O2 2/1 HTR CTRL | Oxygen sensor 2/1 pin 1 |
| 73 | K15 | DK BLU/GRY | COIL 4 CTRL | Ignition coil 4 pin 1 via I9000A pin 3 (DK BLU at coil) |
| 74 | K16 | DK BLU/YEL | COIL 5 CTRL | Ignition coil 5 pin 1 via I9000A pin 4 |
| 75 | K10 | DK BLU | COIL 6 CTRL | Ignition coil 6 pin 1 via I9000A pin 9 (DK BLU/ORG at coil) |
| 79 | K38 | BRN/ORG | INJ 5 CTRL | Fuel injector 5 pin 2 via I9000A pin 23 (BRN/RED at injector) |
| 80 | K58 | BRN/VIO | INJ 6 CTRL | Fuel injector 6 pin 2 via I9000A pin 24 |
| 85 | K44 | DK BLU/YEL | CMP SIG | Camshaft position sensor pin 4 (CMP SIG) |
| 86 | K24 | BRN/BLU | CKP SIG | Crankshaft position sensor pin 2 |
| 87 | K856 | BRN/YEL | 5V SPLY | S856: camshaft position sensor pin 2, camshaft position 2 sensor pin 2, MAP sensor pin 3, transmission solenoid/pressure switch assembly pin 4 |
| 88 | K925 | DK BLU/DK GRN | CKP GND | Crankshaft position sensor pin 1 |
| 89 | K22 | BRN/GRY | TP 1 SIG | Throttle body pin 5 (TP SIG 1) |
| 90 | K122 | BRN/DK GRN | TP 2 SIG | Throttle body pin 3 (TP SIG 2) |
| 93 | G62 | VIO/YEL | OIL PRESS SOL | Oil pump solenoid pin 1 |
| 94 | K78 | BRN/ORG | VVT INT CTRL 2 | Camshaft position 2/1 solenoid pin 1 |
| 95 | K277 | DK BLU | VVT EXT CTRL 2 | Camshaft position 2/2 solenoid pin 1 |
| 96 | K399 | BRN/GRY | O2 2/2 HTR CTRL | Oxygen sensor 2/2 pin 1 |

The upstream sensors use heater pin 2 on bank 1 (oxygen sensor 1/1) and heater pin 1 on bank 2 (oxygen sensor 2/1); the downstream sensors likewise use heater pin 2 on oxygen sensor 1/2 and heater pin 1 on oxygen sensor 2/2. The ground pin swaps with it (pin 1 on the bank 1 sensors, pin 2 on the bank 2 sensors). The pin numbers are given here as printed.

Component locations (diagram pages 1-4): camshaft position 1/2 solenoid — right front of right cylinder bank; camshaft position 1/1 solenoid — left front of right cylinder bank; camshaft position 2/1 solenoid — right front of left cylinder bank; camshaft position 2/2 solenoid — left front of left cylinder bank; oil pump solenoid — left side of engine; oil pressure sensor — on oil filter housing; oil temperature sensor — center rear of engine; intake air temperature sensor — throttle body; manifold absolute pressure sensor — rear of intake manifold; engine coolant temperature sensor — left rear of engine; knock sensor 1 (printed "LEFT KNOCK SENSOR 1") — under intake manifold, in right cylinder bank; knock sensor 2 — under intake manifold, in left cylinder bank; camshaft position sensor — rear of right cylinder bank; camshaft position 2 sensor — rear of left cylinder bank; crankshaft position sensor — left side of flywheel housing; oxygen sensor 1/2 — in right exhaust, downstream of catalytic converter; oxygen sensor 2/2 — in left exhaust, downstream; oxygen sensor 2/1 — in left exhaust, upstream; oxygen sensor 1/1 — in right exhaust, upstream; fuel injectors 1, 3, 5 — under intake manifold, in right cylinder bank; fuel injectors 2, 4, 6 — under intake manifold, in left cylinder bank; ignition coils 1, 3, 5 — top of right cylinder bank; ignition coils 2, 4, 6 — top of left cylinder bank; ignition capacitor — rear of left cylinder bank; ignition capacitor 2 — rear of right cylinder bank; throttle body — right side of engine. Splices: S855, S856 — engine harness, bottom rear of transmission; S342 (the splice on the injector side) — in engine harness; S344 — injector harness, center rear of engine; S167, S902, S903, S904, S916 — no location printed.

Sensor and actuator pinouts as printed:

- Camshaft position sensor — 1 CMP SIG 2 (DK BLU), 2 5V SPLY (BRN/YEL), 3 SENS GND (DK BLU/DK GRN), 4 CMP SIG (DK BLU/YEL).
- Camshaft position 2 sensor — 1 CMP SIG 3 (DK BLU/BRN), 2 5V SPLY (BRN/YEL), 3 SENS GND (DK BLU), 4 CMP SIG 4 (DK BLU/DK GRN).
- Crankshaft position sensor — 1 CKP GND (DK BLU/DK GRN), 2 CKP SIG (BRN/BLU), 3 5V SPLY (BRN/ORG).
- Manifold absolute pressure sensor — 1 MAP SIG (VIO/BRN), 2 SENS GND (DK BLU/DK GRN), 3 5V SPLY (BRN/YEL).
- Engine coolant temperature sensor — 1 (VIO/ORG), 2 (DK BLU/DK GRN). Oil temperature sensor — 1 (VIO/YEL), 2 (DK BLU/DK GRN). Intake air temperature sensor — 1 (DK BLU/GRN), 2 (DK BLU/DK GRN).
- Oil pressure sensor — 1 5V SPLY (BRN/ORG), 2 OIL PRESS SIG (VIO/GRY), 3 SENS GND (DK BLU/DK GRN).
- Knock sensor 1 — 1 (DK BLU/ORG), 2 (BRN/GRN). Knock sensor 2 — 1 (BRN/WHT), 2 (PNK/RED).
- Throttle body — 1 ETC MTR (+) (DK BLU/GRY), 2 ETC MTR (-) (DK BLU/GRN), 3 TP SIG 2 (BRN/DK GRN), 4 5V SPLY (BRN/ORG), 5 TP SIG 1 (BRN/GRY), 6 TP RTN (BRN/DK BLU).
- Oxygen sensor 1/1 — 1 GND (BLK), 2 O2 HTR 1/1 CTRL (BRN/YEL), 3 O2 RTN (BRN/DK GRN), 4 O2 1/1 SIG (DK BLU/BLU).
- Oxygen sensor 2/1 — 1 O2 HTR 2/1 CTRL (BRN/VIO), 2 GND (BLK), 3 O2 RTN (BRN/DK GRN), 4 O2 2/1 SIG (DK BLU/GRN).
- Oxygen sensor 1/2 — 1 GND (BLK), 2 O2 1/2 HTR CTRL (BRN), 3 O2 RTN (DK BLU/DK GRN), 4 O2 1/2 SIG (DK BLU/YEL).
- Oxygen sensor 2/2 — 1 O2 HTR 2/2 CTRL (BRN/GRY), 2 GND (BLK), 3 O2 RTN (DK BLU/DK GRN), 4 O2 2/2 SIG (BRN).
- Camshaft position solenoids and oil pump solenoid — 1 control (PCM driver), 2 GND (BLK).
- Fuel injectors — 1 ASD feed (BRN/WHT from S342), 2 PCM driver.
- Ignition coils — 1 COIL CTRL (PCM driver), 2 FUSED ASD RLY OUTPUT (BRN/GRY from S344). No coil ground pin is drawn.
- Ignition capacitors — 1 (BRN/GRY from S344), case to ground.

## Power supply / relays (diagram pages 3-5)

Totally integrated power module (TIPM), left side of engine compartment. Connector labels are printed after some of the output pins only: on diagram page 3 the pins read 6, 40, 49 (C1), 34, 7 (C7), 15, 16 (C1), 10, 38 (C5), 9 (C2); on diagram page 4 they read 3, 7 (C2), 4, 9 (C5), 14, 16, 26 (C2), 10 (C1), 22 (C2); on diagram page 5, 31 (C6).

- **Auto shut down relay** — terminals 30 and 85 hot at all times. Terminal 87 feeds fuse M21 (20 A) and fuse M19 (25 A). Fuse M21 -> TIPM pin 3 (BRN/GRY) -> I9000A pin 12 -> S344, which feeds pin 2 of all six ignition coils and both ignition capacitors. Fuse M19 -> TIPM C5 pin 9 (BRN/WHT) -> I201A pin 1 -> S342 in the body harness -> PCM C1-74/75/76 (ASD CTRL OUT, F342) and, through I9000A pin 1, S342 in the engine harness, which feeds pin 1 of all six fuel injectors. Coil terminal 86 -> TIPM pin 14 (BRN/WHT, K51) -> PCM C1-80 (ASD RLY CTRL).
- **Fuel pump relay** — terminal 30 hot at all times; terminal 87 -> fuse M25 (20 A) -> TIPM pin 10 (DK BLU/ORG) -> I500A pin 4 -> fuel pump module pin 4 (FUEL PUMP CTRL OUT, circuit N1). The coil is driven inside the TIPM by the circuit board: terminal 85 from "FUEL PMP CTRL" and terminal 86 from "IGN RUN/START". The circuit board input FUEL PMP CTRL is TIPM pin 40 (BRN, K31) -> PCM C1-84.
- **Transmission control relay** — fuse J18 (20 A), hot at all times, feeds terminals 30 and 85. Terminal 87 -> TIPM C2 pin 26 (YEL/ORG) -> S161 -> PCM C1-25/26/27 (T16) and transmission solenoid/pressure switch assembly pin 10. Coil terminal 86 -> TIPM C1 pin 10 (YEL/BRN, T15) -> PCM C1-7 (TRANS CTRL); the same node is tied to the circuit board "TRANS CTRL".
- **Vacuum pump relay** (separate relay, left side of engine compartment) — pin 1 FUSED B (+) (YEL/RED) from TIPM pin 16, fuse M3 (20 A), hot at all times; pin 2 IGN SW (BRN/GRN) from TIPM C2 pin 7, fuse M15 (20 A), hot with run/start relay energized; pin 4 -> vacuum pump pin 1 (DK GRN/GRY); pin 5 (DK GRN/YEL, T110) -> PCM C1-77.
- **Fuse M15 (20 A)**, hot with run/start relay energized, also feeds TIPM pin 4 (PNK/GRN, drawn dashed) -> S225 -> shift lever assembly pin 3 (IGN RS).
- **Fuse M33 (10 A)**, hot with run/start relay energized -> TIPM C2 pin 22 (PNK/GRY, F202) -> PCM C1-23 (IGN RUN/START).
- **Fuse M37 (10 A)**, hot with run/start relay energized -> TIPM C5 pin 38 (PNK/GRN, drawn dashed) -> S321 -> stop lamp switch pin 4 (IGN RS).
- **Fuse M28 (10 A)**, hot at all times -> TIPM C2 pin 9 (RED, A209) -> PCM C1-96 (FUSED B (+)).
- **Fuse M1 (15 A)**, hot at all times -> TIPM C6 pin 31 (GRN/RED, drawn dashed) -> S476 -> stop lamp switch pin 5 (FUSED B (+)).
- **TIPM circuit board signals** — pin 6 A/C CLUTCH CONTROL (BLU/ORG, C13) -> PCM C1-79; pin 49 IGN OFF/RUN/START (PNK/WHT, F1) -> PCM C1-47; pin 34 SW RTN (GRN/TAN, P37) -> S202; pin 7 FUEL LVL SENS SIG (DK BLU/WHT, N4) -> I500A pin 3 -> fuel pump module pin 3; pin 15 CAN C (-) (WHT/BLU, D64) and pin 16 CAN C (+) (WHT/GRN, D65) to the computer data lines system.

Grounds: G816A — left side of transmission (PCM C1-52/53/72, all four O2 sensor GND pins through S903, the four camshaft position solenoids and the oil pump solenoid through S916); G803A — rear of engine (vacuum pump); G901A — base of left "B" pillar (stop lamp switch); G903A — base of right "D" pillar (evap system monitor switch); G917A — left end of dash (shift lever assembly); G933A — base of right "D" pillar (fuel pump module pin 1 GND, BLK/GRN, circuit Z910, via I500A pin 1).

Other modules on the same diagram (not PCM pins): cluster connector C1 pins 1 CAN IHS (+) (WHT/GRY) and 2 CAN IHS (-) (WHT/ORG) to the computer data lines system; WIN wireless ignition node pins 5 CAN C (+) (WHT/LT BLU) and 6 CAN C (-) (WHT/BRN) to the computer data lines system, 7 BTSI UNLK CTRL (BRN/YEL) to shift lever assembly pin 1 and 12 TRS PARK SIG (YEL/DK BLU) to shift lever assembly pin 2; fuel pump module (top of fuel tank) pins 1 GND, 2 SW RTN (DK BLU/YEL, GRN/TAN after I500A pin 2, circuit P37), 3 FUEL LVL SENS SIG (DK BLU/VIO, DK BLU/WHT after I500A pin 3, circuit N4) and 4 FUEL PUMP CTRL OUT (DK BLU/ORG, N1); brake fluid level sensor (brake fluid reservoir) pin 2 SW RTN (GRN/TAN). S202 (body harness, under center console) joins the fuel pump module SW RTN, the brake fluid level sensor SW RTN and TIPM pin 34, and has a dashed GRN/TAN branch to the door locks system. The fuel level sender and the brake fluid level sensor report to the TIPM, not the PCM.
