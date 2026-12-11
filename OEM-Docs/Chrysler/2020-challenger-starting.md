# 2020 Dodge Challenger RWD V8-5.7L — starting circuit

Transcribed from [2020-challenger-starting.pdf](2020-challenger-starting.pdf) (ALLDATA "Starting/Charging - Starting Circuit" wiring diagram, Starting and Charging, Electrical - Interactive Color (Non OE), one diagram page = PDF page 2, sheet 701306; PDF page 1 carries only the vehicle heading). The vehicle printed in the PDF, "2020 Dodge Challenger RWD V8-5.7L", agrees with the file name.

The drawing is shared across engines and transmissions. Variant markers as printed: (1) 3.6L, (2) except 3.6L; the clutch interlock switch is marked (M/T) and the SBW Cygnus TCM module (A/T); splice names are printed per engine. The 5.7L follows the (2) branches. Wire colors are abbreviated as in the source (BLK black, BRN brown, RED, GRN green, YEL yellow, BLU blue, VIO violet, WHT white, GRY grey, ORG orange, TAN; DK = dark). Pins not listed are not connected in this diagram.

## PCM pins used for starting

Powertrain control module — right rear of engine compartment.

| Pin | Circuit | Wire | Function (as printed) | Connects to |
|-----|---------|------|----------------------|-------------|
| C1-81 | T752 | DK GRN/ORG | STARTER RLY CTRL | Starter relay coil pin 85 (front PDC pin 27C) |
| C1-57 | D27 | TAN/WHT | CAN C (+) | Computer data lines system |
| C1-33 | D28 | YEL | CAN C (-) | Computer data lines system |
| C1-39 | T26 | DK GRN/ORG | CLUTCH UPSTOP SIG | Clutch interlock switch (M/T) pin 1 |
| C2-53 | Z902 | BLK | GND | Ground G101 |

The connector label "C2" is printed under pin 53. [2020-challenger-5.7-ecu.md](2020-challenger-5.7-ecu.md) draws the G101 grounds on C1-52/53/72 (circuit Z903) and C2-53 as the 6.4L short runner valve signal; the disagreement is in the source diagrams.

## Starter relay

Front power distribution center assembly — right side of engine compartment.

| Relay pin | PDC pin | Wire | Connects to |
|-----------|---------|------|-------------|
| 86 (coil) | 27D | BLU/TAN (K90) | Body control module C1 pin 19 (STARTER RLY CTRL) |
| 85 (coil) | 27C | DK GRN/ORG (T752) | PCM C1-81 (STARTER RLY CTRL) |
| 30 | 27A | VIO/RED | Front PDC pin 4B, fuse 4 (30 A), fed from the PDC battery bus |
| 87 | 27B | YEL/GRY | Starter pin 1 (solenoid pull-in and hold-in windings) via XY200A pin 1 |
| 87A | — | — | Not connected |

The relay coil sits between the body control module and the PCM; both modules print "STARTER RLY CTRL" and the diagram does not say which side is switched high or low.

## Battery feeds

- Battery (+) -> RED -> pass through post C1 (FSD B (+)). Pass through post C2 (B (+)) -> BRN/RED:
  - (2) except 3.6L: BRN/RED -> front PDC battery bus; from the same PDC bus a second BRN/RED -> splice SA11B (5.7L & 6.4L) / SA11E (6.2L) -> BRN/RED -> starter battery terminal, and BLU (or TAN) -> generator.
  - (1) 3.6L: BRN/RED -> SA11Q -> BRN/RED -> starter battery terminal, and SA11Q -> BRN/RED -> SA11P (3.6L) -> BLU (or TAN) -> generator; the front PDC battery bus connects to SA11P through BRN/RED and splice SA11R.
- Battery (+) -> RED -> rear power distribution center assembly (rear right center of luggage compartment) -> fuse 33 (15 A) -> pin 33B (RED) -> SA910B, which feeds keyless ignition node module pin 6 via XY420A pin 8 (RED, A910) and radio frequency hub module C1 pin 8 (RED, A910), both FSD B (+).
- Battery (-) -> intelligent battery sensor B (-) (on battery negative harness); sensor C2 GND (BLK) -> G2A (luggage compartment, battery negative ground).
- Starter — grounded through its case; pin 1 YEL/GRY is the solenoid feed from the starter relay.

## Other modules

| Module / connector | Pin | Circuit | Wire | Function (as printed) | Connects to |
|--------------------|-----|---------|------|----------------------|-------------|
| Body control module C1 | 19 | K90 | BLU/TAN | STARTER RLY CTRL | Starter relay coil pin 86 (front PDC pin 27D) |
| Body control module C5 | 25 | D45 | BRN | CAN C (+) | Computer data lines system |
| Body control module C5 | 26 | D46 | YEL | CAN C (-) | Computer data lines system |
| Body control module C5 | 10 | T824 | YEL/DK BLU | TRS PRK SIG | (1) 3.6L: radio frequency hub module C1 pin 2 |
| Clutch interlock switch (M/T) | 1 | — | DK GRN/ORG | CLUTCH UPSTOP SIG | PCM C1-39 |
| Clutch interlock switch (M/T) | 2 | T141 | YEL/ORG | CLUTCH INTERLOCK SIG | Radio frequency hub module C1 pin 7 via XY250A pin 17 |
| Clutch interlock switch (M/T) | 3 | — | BLK | GND | Ground G102 |
| SBW Cygnus TCM module (A/T) | 15 | T824 | YEL/DK BLU | TRS PARK SIG | (2) except 3.6L: radio frequency hub module C1 pin 2 via XY200A pin 19 and XY251A pin 11 |
| SBW Cygnus TCM module (A/T) | 6 | D30 | YEL | CAN C (-) | Computer data lines system |
| SBW Cygnus TCM module (A/T) | 5 | D29 | VIO/WHT | CAN C (+) | Computer data lines system |
| Keyless ignition node module | 6 | A910 | RED | FSD B (+) | SA910B via XY420A pin 8 (rear PDC fuse 33, 15 A) |
| Keyless ignition node module | 5 | D122 | WHT/GRN | SECURITY K LINE COMM | Radio frequency hub module C1 pin 10 via XY401A pin 9 |
| Keyless ignition node module | 4 | G201 | VIO/BLU | IGN SW POS SIG | Radio frequency hub module C1 pin 9 via XY401A pin 11 |
| Keyless ignition node module | 3 | Z910 | BLK | GND | Ground G911 |
| Radio frequency hub module C1 | 9 | G201 | VIO/BLU | IGN SW POS SIG | Keyless ignition node module pin 4 |
| Radio frequency hub module C1 | 10 | D122 | WHT/GRN | SECURITY K LINE COMM | Keyless ignition node module pin 5 |
| Radio frequency hub module C1 | 8 | A910 | RED | FSD B (+) | SA910B (rear PDC fuse 33, 15 A) |
| Radio frequency hub module C1 | 7 | T141 | YEL/ORG | CLUTCH INTERLOCK SIG | Clutch interlock switch pin 2 |
| Radio frequency hub module C1 | 11 | D40 | YEL | CAN C (-) | Computer data lines system |
| Radio frequency hub module C1 | 12 | D39 | DK BLU | CAN C (+) | Computer data lines system |
| Radio frequency hub module C1 | 2 | T824 | YEL/DK BLU | TRS PARK SIG | (1) body control module C5 pin 10; (2) SBW Cygnus TCM module pin 15 |

Keyless ignition node module pins 1 and 2 are drawn without wires.

Component locations: body control module — right end of dash; clutch interlock switch — on clutch master cylinder; SBW Cygnus TCM module — right side of transmission; keyless ignition node module — lower left center of dash; radio frequency hub module — under center of hat shelf. Grounds: G101 and G102 — right front of engine compartment; G911 — left side of dash, behind I/P cluster; G2A — luggage compartment, battery negative ground.
