# Idle Control

Idle control holds engine RPM steady when your foot is off the throttle. Idle RPM depends on three things: fuel, timing and air. In rusEFI, idle control sets how far an idle valve, or the electronic throttle itself, is open, and it can also trim ignition timing. For the air, idle control in rusEFI calculates one number, the idle position from 0 to 100%, and sends it to the idle valve or the electronic throttle. Besides the air and the timing loop, the **Idle** menu has two optional settings for idle, the table **Idle VE** and the curve **Idle Ignition advance**: see [Idle VE and ignition tables](#idle-ve-and-ignition-tables).

New to idle control? Start with [Idle Control Basics](Idle-Control-Basics). This page explains how rusEFI does it in detail and describes relevant settings.

## Where idle lives in rusEFI

| Part | What it gives you |
|---|---|
| rusEFI tuner, Tuning tab, **Idle** menu | idle settings, tables and curves |
| rusEFI tuner, **Cranking** menu | **Cranking Air Amount vs CLT**: valve opening while cranking |
| rusEFI tuner, **Controller > Bench test** | **Idle Air Valve** button to test the valve with the engine off |
| Indicators, gauges and live data | what idle control is doing right now: see [Monitoring](#monitoring) |
| [Lua](Lua-Scripting) | `setIdleAdd(percent)` adds air from a script; `setParkNeutral(active)` reports Park/Neutral |
| [rusEFI Online](Online) | tunes from engines like yours, and the place to share your tune and log when you ask for help |

## How rusEFI calculates idle

rusEFI calculates idle in six steps:

1. [Target RPM](#target-rpm): the RPM idle control aims for.
2. [Idle detection](#idle-detection): Idling, Coasting or Running.
3. [Open-loop position](#open-loop-position): the base position from tables and adders; while cranking and after start, [Cranking and after start](#cranking-and-after-start); after you lift off, [Return to idle](#return-to-idle).
4. [Closed loop on air](#closed-loop-on-air) (optional): a correction from the RPM error.
5. [Closed loop on timing](#closed-loop-on-timing) (optional): a correction of ignition advance.
6. [Idle position](#idle-position-for-each-valve-type): the result, 0 to 100%, for your valve.

## Target RPM

Target RPM is the RPM that idle control tries to hold. It comes from the curve **Idle Target RPM from CLT**, so the target follows coolant temperature: a cold engine idles higher. While the A/C is requested, the target is the maximum of this curve and **A/C RPM target**.

While the A/C button is on: `target RPM = maximum of (Idle Target RPM from CLT, A/C RPM target)`. Otherwise the target is the curve alone.

The target can also sit above the curve for **Ramp target duration** after the engine comes back to Idling, when **Ramp target on return to idle** is on (see [Return to idle](#return-to-idle)). With a failed coolant sensor, the target is the curve's value at 0 °C (see [Sensor failures](#sensor-failures)).

Example: the curve gives 1000 RPM at 20 °C and 800 RPM at 90 °C, and **A/C RPM target** is 900. At 20 °C with the A/C on, the target is 1000 RPM, the maximum of 1000 and 900. At 90 °C, the target is 800 RPM, or 900 RPM with the A/C on.

The numbers in the examples only show the arithmetic; they are not settings to use.

In rusEFI, the A/C request is the A/C button, not the compressor output. With **A/C compressor delay** above 0, the compressor output switches on that many seconds after the A/C turns on, so the extra air comes before the extra load.

| Setting | What it does |
|---|---|
| **Idle Target RPM from CLT** (**Idle** menu) | Target RPM by coolant temperature, in RPM; between two points of the curve, rusEFI interpolates. |
| **A/C RPM target** (**Open Loop Idle** panel; **A/C Idle RPM** in the A/C settings) | Target RPM while the A/C button is on, in RPM; it acts only where it is higher than the curve. |

## Idle detection

Idle detection decides from the throttle (or pedal), RPM, vehicle speed, the clutch and how far the after-start taper has run which state the engine is in: Cranking, after-start taper, Idling, Coasting or Running.

How it works: [Idle controller states](Idle-Controller-States).

The settings are in **Idle > Idle settings**, panel **Idle Detection Thresholds**.

| Setting | What it does |
|---|---|
| **TPS threshold** | Throttle position, in %, above which the engine is Running at any RPM, unless it is still Cranking; below it the engine can be idling. When an accelerator pedal sensor is set up, rusEFI checks the pedal instead. The same threshold also sets where closed loop on air fades to zero, where the dashpot adder is full, and where the idle tables hand over to the main tables. |
| **RPM upper limit** | How far above the target RPM the engine still counts as idling, in RPM. rusEFI leaves idle above target + 1.5 × **RPM upper limit** and comes back to idle below target + **RPM upper limit**. A larger value keeps the engine Idling up to a higher RPM, and it also caps where **Ramp target on return to idle** starts. |
| **RPM deadzone** | Width of the dead zone on each side of the target, in RPM. Inside it, rusEFI does not update the PID (the proportional-integral-derivative controller of [closed loop on air](#closed-loop-on-air)) and keeps the last correction; for half a second after the A/C switches on or off, the dead zone is ignored. A larger value stops small wobbles from moving the valve, and leaves an error up to its width uncorrected. |
| **Max vehicle speed** | Vehicle speed above which, with the clutch released, the engine counts as Running unless it is Coasting; closed loop is off in both states. 0 switches this check off. |

## Open-loop position

The open-loop position is the base idle position that rusEFI takes from tables and adders, without comparing RPM with the target. rusEFI always calculates it: in the default **Idle control mode**, **Open Loop**, it is the whole result, and in **Open Loop + Closed Loop** the air correction is added to it.

Adders come from the A/C, the fans, Park or Neutral, a Lua script (`setIdleAdd`) and the dashpot (see [Return to idle](#return-to-idle)). The fan adders apply while their fan output is on, except while Cranking and while Coasting with **Separate coasting idle table** on. The A/C adder applies while the A/C button is on, when the engine is Idling or in the after-start taper, or Coasting with **Separate coasting idle table** on.

`open-loop position = table + adders, limited to 0-100%`

Example: the table gives 30% for the coolant temperature and the target, the A/C adds 5% and a fan adds 2%. The open-loop position is 30 + 5 + 2 = 37%.

In rusEFI, the A/C and fan adders follow the A/C button and the fan outputs, not RPM, so the position changes with these loads at once instead of waiting for RPM to fall.

The Park or Neutral, A/C and fan adders and **A/C RPM target** are in the **Open Loop Idle** panel of **Idle > Idle settings**. The dashpot is in **Extra Idle Features**, and the Lua adder has no setting: it comes from `setIdleAdd`.

| Setting | What it does |
|---|---|
| **Idle control mode** | **Open Loop** (the default): the open-loop position is the idle position. **Open Loop + Closed Loop**: closed loop on air adds its correction (see [Closed loop on air](#closed-loop-on-air)). **Open Loop** does not compare RPM with the target, so it cannot correct an RPM error. **Open Loop + Closed Loop** adds a correction from the RPM error, and too much **P-factor** or **I-factor** makes RPM swing. |
| **Idle Position from CLT vs Idle Target RPM** (**Idle** menu) | Base position in %, by coolant temperature (columns) and target RPM (rows); between cells, rusEFI interpolates. A solenoid valve rests at the first cell of this table from the moment its output starts until idle control takes over. |
| **Fan #1 adder**, **Fan #2 adder** (**Idle adder** in the fan settings) | Percent added to the position while that fan output is on; not while Cranking, and not to the coasting table. |
| **A/C adder** (**A/C Idle adder** in the A/C settings) | Percent added while the A/C button is on: in Idling, in the after-start taper, and to the coasting table. |
| **Idle modifier when in P or N** | Percent added while a Lua script reports Park or Neutral with `setParkNeutral`; a negative value lowers the position by that much. |

## Cranking and after start

While cranking, the idle position comes from **Cranking Air Amount vs CLT** instead of **Idle Position from CLT vs Idle Target RPM**, and the valve holds this cranking position. After start, the after-start taper blends from the cranking position to the running open-loop position.

`position = cranking position + (running position - cranking position) × taper fraction`

The taper fraction rises to 1 over the length set in **Idle After Start (Crank-to-Run) Taper vs CLT** and stays at 1 after that; how that length is counted is explained on [Idle controller states](Idle-Controller-States). Closed loop on air stays off until the taper ends.

Example: halfway through the taper, with 50% for cranking and 30% for running, the valve gets 50 + (30 - 50) × 0.5 = 40%.

| Setting | What it does |
|---|---|
| **Cranking Air Amount vs CLT** (**Cranking** menu) | Valve position while cranking, in %, by coolant temperature. |
| **Idle After Start (Crank-to-Run) Taper vs CLT** (**Idle** menu) | Length of the after-start blend, by coolant temperature. A larger value blends more slowly and starts closed loop on air later. |

Fuel during cranking and after start is in the Cranking menu: see [Cranking](Cranking).

## Return to idle

Three features act when you lift off the throttle and the engine comes back to idle: the dashpot, the coasting table and the target ramp. They are in the **Extra Idle Features** panel.

The dashpot adds air as the throttle opens, from nothing at a closed throttle to the full **Dashpot coasting-to-idle Initial idle Adder** at **TPS threshold**. After you lift off, the full adder stays for **Dashpot coasting-to-idle Hold time**, then fades to nothing over **Dashpot coasting-to-idle Decay time**. Example: with an adder of 10%, a hold time of 1 s and a decay time of 2 s, the valve gets 10% extra for 1 second after you lift off, 5% one second later, and nothing after 3 seconds.

The target ramp works when the engine enters Idling. The target then starts at the current RPM, kept between the normal target and the normal target + **RPM upper limit**, and falls in a straight line to the normal target over **Ramp target duration**. Example: with a target of 800, an **RPM upper limit** of 300 and a duration of 3 s, an engine that enters Idling at 1000 RPM gets a target of 1000, then 900 after 1.5 s, and 800 after 3 s.

| Setting | What it does |
|---|---|
| **Dashpot coasting-to-idle Initial idle Adder**, **Dashpot coasting-to-idle Hold time**, **Dashpot coasting-to-idle Decay time** | The dashpot above: adder in %, times in seconds. This works like a slow pedal release and helps avoid stalls. |
| **Separate coasting idle table** | While Coasting, the valve follows **Idle > Coasting Idle position** (position in % by RPM) instead of the normal open-loop position; the **A/C adder** is added while the A/C button is on. Helps engines that have trouble returning to idle. |
| **Ramp target on return to idle**, **Ramp target duration** | The target ramp above, with the duration in seconds. Both can be changed only with **Idle control mode** at **Open Loop + Closed Loop**, and **Ramp target duration** only with **Ramp target on return to idle** on. Helps prevent RPM from dipping below the target. |

## Closed loop on air

Closed loop on air is a PID controller that compares RPM with the target RPM and adds a correction to the open-loop position. It works when **Idle control mode** is **Open Loop + Closed Loop** and the throttle (or pedal) sensor works; its settings are in the **Closed Loop Idle** panel of **Idle > Idle settings**.

Closed loop on air works only while the engine is Idling, and rusEFI resets it each time the engine leaves Idling: see [Idle controller states](Idle-Controller-States). When the engine is Idling again, closed loop restarts gently: the error fades in over one second.

The **Idle PID error** gauge shows the error of the last PID update: the target RPM minus the RPM, positive below the target, after **PID Extra for low RPM** and the fade-in. Inside the **RPM deadzone** the PID does not update, so the gauge keeps its last value, and the reset when the engine leaves Idling sets it to 0.

`idle position = open-loop position + air correction, limited to 0-100%`

The air correction is the sum of three terms, P, I and D. How each term works: [Open and closed loop](Open-And-Closed-Loop).

The correction is full at 0% throttle and fades to zero at **TPS threshold**. Example: with **TPS threshold** at 4% and the throttle at 2%, half of the correction is used. So a closed throttle that reads above 0% weakens closed loop on air.

| Setting | What it does |
|---|---|
| **P-factor** | The correction for the error right now, in % of idle position per RPM of error. A larger **P-factor** reacts harder, but too much makes RPM swing around the target. |
| **I-factor** | Adds up the error over time, in % of idle position per RPM of error per second; while an error outside the **RPM deadzone** remains, I keeps changing until it reaches **iTerm Min** or **iTerm Max**. I removes the error that P leaves; too much **I-factor** makes RPM overshoot and swing. |
| **D-factor** | Reacts to how fast the error changes, in % of idle position per RPM/s of error change. D damps fast changes, but it also reacts to noise in RPM and can make the correction jumpy. |
| **Min**, **Max** | Lowest and highest air correction, in % of idle position: whatever P + I + D gives, the correction stays between them. |
| **iTerm Min**, **iTerm Max** | Lowest and highest value of the I term, in % of idle position. Without such a limit, I keeps growing while the correction is held at **Min** or **Max**; after RPM passes the target, the large I holds the valve at the limit for a while, and RPM overshoots. |
| **PID Extra for low RPM** | While RPM is below the target, the error counts this many percent more, so the correction reacts harder where the engine could stall. With 20%, 100 RPM below the target counts as 120 RPM. Above the target it has no effect. |
| **Use IAC PID Multiplier Table** | Scales the air correction by engine load and RPM with the table **Idle > IAC PID multiplier**: 1 keeps the correction, 0.5 halves it, 0 removes it at that load and RPM. The PID still runs underneath, so its I term still adds up the error. Values above 1 count as 1. |

## Closed loop on timing

Closed loop on timing is a second PID that adds or removes ignition advance to hold idle RPM at the target. It works when **Enable closed loop idle ignition timing** is on. It exists because a small change of ignition advance changes RPM much faster than a change of air through the valve. Its correction goes into ignition advance, not into the idle position. Like closed loop on air, it works only while Idling.

**Soft entry time** fades the timing correction in the first time the engine reaches Idling after the ECU is powered up: its error counts from nothing at that moment to full after **Soft entry time** seconds. rusEFI keeps that window, counted from the end of cranking, until the ECU is powered off, so on a later start the fade runs over the same seconds after cranking, not from the moment the engine reaches Idling. Example: with 2 s, one second after the engine first reaches Idling the error counts half.

How P, I and D work: [Open and closed loop](Open-And-Closed-Loop).

| Setting | What it does |
|---|---|
| **Enable closed loop idle ignition timing** (**Idle > Closed-loop Ignition idle timing**) | Switches the timing loop on; it acts only while Idling. |
| **Proportional gain**, **Integral gain**, **Derivative gain** | Gains of the timing loop. **Proportional gain** is in degrees of advance per RPM away from the target: 0.05 means 5 degrees per 100 RPM. |
| **Min adjustment (retard)**, **Max adjustment (advance)** | Lowest and highest timing correction, in degrees: whatever the timing loop calculates, the correction stays between them. |
| **Soft entry time** | The fade-in above, in seconds. |

## Idle position for each valve type

The idle position is a percentage from 0 to 100%, and rusEFI turns it into the command each valve type understands. So steps 1 to 5 work the same for every valve type.

Example for an idle position of 40%:

| Valve | What 40% becomes |
|---|---|
| Solenoid valve | PWM duty 40% |
| Double solenoid valve | opening solenoid 1% + 98% × 40% = 40.2%, closing solenoid 1% + 98% × 60% = 59.8%: the two duties move in opposite directions and stay between 1% and 99% |
| Stepper valve, **Stepper total steps** 200 | 40% of 200 = 80 steps |
| Electronic throttle, **Electronic throttle idle range** 5% | 40% of 5% = 2% throttle when the pedal asks for nothing; the throttle target range becomes 2-100%, while the pedal still runs from 0 to 100%. At an idle position of 100%, the throttle opens to the whole idle range. See [Electronic Throttle Body](Electronic-Throttle-Body). |
| DC motor idle valve | target position 40% |

## Idle VE and ignition tables

The idle tables replace the main ignition and VE tables near idle. Both are used while idling, and during the after-start taper if **Separate idle tables for cranking taper** is on. They apply fully up to half of **TPS threshold** and blend into the main tables at **TPS threshold**. Example: with **TPS threshold** at 4%, the idle tables apply fully up to 2% throttle, and from 4% the main tables apply.

| Setting | What it does |
|---|---|
| **Separate idle ignition table** (**Extra Idle Features**) | Enables **Idle > Idle Ignition advance** (advance by RPM). **Use idle ignition table while coasting** uses it while coasting too. |
| **Separate idle VE table** (**Extra Idle Features**) | Enables **Idle > Idle VE**. |
| **Override Idle VE table load axis** (**Extra Idle Features**) | Load axis of **Idle VE**: the same load as the main VE table, MAP, or TPS; it can be changed only with **Separate idle VE table** on. |
| **Separate idle tables for cranking taper** (**Extra Idle Features**) | Uses both idle tables during the after-start taper too. |

## Hardware

How it works: [Stepper motor](Stepper-Motor).

The valve settings are in **Idle > Idle hardware**. The dialog says the ECU must be rebooted after changes there. On some boards this dialog, or parts of it, are hidden.

| Valve type | Settings |
|---|---|
| Solenoid | **Idle Solenoid Primary output**; **Idle Solenoid Frequency**, the PWM frequency in Hz; **Idle Solenoid output(s) Mode**: default, default inverted, open collector or open collector inverted. |
| Double solenoid (some Subaru, Mazda, BMW: rest position in the middle, one solenoid opens, the other closes) | **Double Solenoid Mode**, **Idle Solenoid Secondary output** |
| Stepper | see [Stepper idle valve wiring](#stepper-idle-valve-wiring) below |
| DC motor idle valve with a position sensor | Set an H-bridge function to **Idle Valve**. The sensor is in **Sensors > ETB-style Idle valve position sensor**: its **Input**, and its voltage with the valve closed (**Min (valve closed, low idle)**) and open (**Max (valve open, high idle)**), in mV. |
| Electronic throttle | no extra valve: set **Electronic throttle idle range**, in % (**ETB idle maximum angle** in the electronic throttle settings) |

A solenoid valve is switched off at zero RPM, unless **Keep powered while engine stopped** is on: then it holds the cranking position for a minute after the engine stops. Switching the valve off makes it quieter and saves power; keeping it powered is for valves that must rest somewhere other than unpowered, and the one-minute limit protects the coil and the battery.

**Bench test.** In **Controller > Bench test**, the **Idle Air Valve** button lets the idle controller drive a solenoid valve for 3 seconds with the engine off. In double solenoid mode both solenoids are driven.

### Stepper idle valve wiring

rusEFI drives a stepper idle valve in one of three ways, and each needs different hardware. A stepper driver chip takes step, direction and enable signals from the ECU. Two H-bridges drive the two coils of a 4-wire stepper. Four ECU outputs drive the coils directly.

| Stepper driver | Settings |
|---|---|
| Stepper with a step/direction driver | **Use Stepper**, then **Idle Stepper Step Pin**, **Idle Stepper Dir Pin**, **Idle Stepper Dir Pin Mode**, **Idle Stepper Enable Pin** |
| Stepper driven by two H-bridges | **Use Stepper**, **Drive stepper with dual H bridges**, and the pins of each H-bridge in **H-Bridge Hardware No1** and **H-Bridge Hardware No2**. Turn on **Inverted driver pins** for an H-bridge driver that inverts its signals. |
| Stepper driven by four outputs | **Use Stepper**, **Drive stepper with PushPull outputs**, **Stepper A+** to **Stepper B-** |

For a stepper also set **Stepper total steps** and **Stepper reaction time**.

With two H-bridges, the **Micro-Stepping** panel offers more:

| Setting | What it does |
|---|---|
| **Stepping Mode** | Full steps, or each step split into micro-steps with smoothly changing coil currents; each micro-step waits **Stepper reaction time** divided by their number, but at least 1 ms. |
| **Min. Duty Cycle**, **Max. Duty Cycle** | With micro-steps only, in %: **Max. Duty Cycle** limits the coil current while the stepper moves, and while it stands still the coils get the minimum of (**Min. Duty Cycle**, **Max. Duty Cycle**); 100% means no limit. |

### Valve initialization

rusEFI knows where a stepper valve is only by counting its steps. So it sets the valve up when the ECU starts, and again when ignition voltage comes back after a loss. Without ignition voltage the valve does not move.

Parking gives the count a known start: rusEFI retracts the valve by **Stepper total steps** plus **Stepper parking extra steps, %** of that number, and counts the end it reached as position 0. For example, 100 total steps and 20% extra steps give 120 parking steps. The extra steps make up for steps that some old motors skip.

With **Force parking every restart** on, rusEFI parks the valve every time it sets it up. It is on in the default configuration. With it off, rusEFI parks only when it has no saved valve position, or when the throttle (or pedal) is above 90% at startup with the engine not running. Otherwise it does not park and starts from the saved position: rusEFI saves the valve position in a backup register after every step.

Then rusEFI moves the valve one step at a time to the position the idle controller asks for. Each step waits at least one **Stepper reaction time** (and at least 1 ms), so this setting sets how fast the valve moves, while parking too. Example: with a reaction time of 10 ms, parking 120 steps takes at least 1.2 seconds.

A solenoid valve needs no initialization: rusEFI starts its PWM output when the ECU starts, and the duty follows the idle position.

## Sensor failures

When a sensor that idle control reads has failed, rusEFI uses a fallback:

- Coolant sensor: rusEFI uses 0 °C instead, meant to give a safe, somewhat high idle. The target and the table then use their 0 °C values, even on a warm engine.
- Throttle or pedal sensor: rusEFI treats the engine as Running, and closed loop on air stays off.

## Monitoring

- **Idling** indicator: on while idling and during the after-start taper. **Coasting**: on while the engine is Coasting.
- Gauges **Idle position**, the result of the whole calculation, and **Idle PID error**, the RPM error that closed loop on air works on. For a stepper, **Idle steps** shows the target position in steps; it holds only 0 to 255, so a target above 255 steps does not show correctly. For a DC motor idle valve, **Idle: Position sensor** shows where the valve is.
- **View > idle_state**: live data with the target RPM, the entry and exit thresholds, closed loop active, the dead zone, the base position and the closed-loop correction. **idle_state** also shows indicators for the idle detection conditions except **TPS threshold** and the clutch (`isCranking`, `badTps`, `looksLikeCoasting`, `looksLikeRunning`, `looksLikeCrankToIdle`), and graphs of the target and both RPM lines. Log names start with `Idle:`.

## Symptoms and the settings involved

| What you see | What happens and which settings are involved |
|---|---|
| Idle hangs high after revving and never comes down | RPM stays above target + **RPM upper limit**, so rusEFI stays in Coasting, where closed loop is off: see [Idle controller states](Idle-Controller-States). Involved: **Idle Position from CLT vs Idle Target RPM**, **RPM upper limit**. |
| **Idling** never turns on | One of the idle detection conditions is not met; **View > idle_state** shows each one except **TPS threshold** and the clutch. Involved: **TPS threshold**, **Max vehicle speed**, TPS calibration or a TPS error. |
| Idle RPM swings up and down | Involved: **I-factor** (too much makes RPM swing), **RPM deadzone** (no correction close to the target, to prevent swinging), ignition timing that drops as RPM drops (can make the swings bigger). |
| Dips or stalls when coming back to idle | Involved: the dashpot, **Separate coasting idle table**, **Ramp target on return to idle** (see [Return to idle](#return-to-idle)). |
| Drops when the fan or A/C turns on | Involved: **Fan #1 adder**, **Fan #2 adder**, **A/C adder**. |
| Starts, then dies | Involved: **Idle After Start (Crank-to-Run) Taper vs CLT**, and **After-start enrichment** in the Cranking menu: see [Cranking](Cranking). |

Still stuck: share your tune and a log on [rusEFI Online](Online) and see [Support](Support).

## Technical sources

- Idle logic: `firmware/controllers/actuators/idle_thread.cpp`; output to the valve: `firmware/controllers/actuators/idle_hardware.cpp` (`applyIACposition`, `startIdleSolenoidPwm`, `initIdleHardware`), called on configuration changes from `firmware/hw_layer/hardware.cpp`; stepper parking and stepping: `firmware/hw_layer/stepper.cpp`, `firmware/hw_layer/stepper_dual_hbridge.cpp`; electronic throttle idle: `firmware/controllers/actuators/electronic_throttle.cpp`; timing: `firmware/controllers/algo/ignition/ignition_state.cpp`; idle VE: `firmware/controllers/algo/airmass/airmass.cpp`; bench test: `firmware/controllers/actuators/idle_thread_io.cpp`.
- Dialogs and menus: `firmware/tunerstudio/tunerstudio.template.ini` (`idleSettings`, `idlehw`, `idleSolenoid`, `idleStepper`, `idleStepperMicro`, `stepperHbridgeHardware`, `idleStepperHw`, `stepperDirectDriveHardware` (and their dialog help), `idleGating`, `idleOpenLoop`, `idlePidSettings`, `idleExtra`, `idleTimingPidCorrDialog`, `testMisc`), `firmware/tunerstudio/top_level_menu.ini`.
- Settings: `firmware/integration/rusefi_config.txt`: `idleMode`, `idleRpmPid`, `idlerpmpid_iTermMin`, `idlerpmpid_iTermMax`, `pidExtraForLowRpm`, `useIacPidMultTable`, `iacPidMultTable`, `idlePidDeactivationTpsThreshold`, `idlePidRpmUpperLimit`, `idlePidRpmDeadZone`, `maxIdleVss`, `cltIdleRpm`, `cltIdleCorrTable`, `cltCrankingCorr`, `afterCrankingIACtaperDuration`, `acIdleRpmTarget`, `acIdleExtraOffset`, `fan1ExtraIdle`, `fan2ExtraIdle`, `idleParkNeutralOffset`, `iacByTpsTaper`, `iacByTpsHoldTime`, `iacByTpsDecayTime`, `useIacTableForCoasting`, `iacCoasting`, `idleReturnTargetRamp`, `idleReturnTargetRampDuration`, `useIdleTimingPidControl`, `idleTimingPid`, `idleTimingSoftEntryTime`, `useSeparateAdvanceForIdle`, `useIdleAdvanceWhileCoasting`, `useSeparateVeForIdle`, `idleVeOverrideMode`, `useSeparateIdleTablesForCrankingTaper`, `etbFunctions`, `useStepperIdle`, `useHbridgesToDriveIdleStepper`, `useRawOutputToDriveIdleStepper`, `stepperDcInvertedPins`, `stepperNumMicroSteps`, `stepperMinDutyCycle`, `stepperMaxDutyCycle`, `stepperDirectionPinMode`, `idleStepperTotalSteps`, `idleStepperReactionTime`, `stepperParkingExtraSteps`, `stepperForceParkingEveryRestart`, `etbIdleThrottleRange`, `isDoubleSolenoidIdle`, `keepIdleSolenoidWhenStopped`, `idlePositionChannel`, `idlePositionMin`, `idlePositionMax`.
- Live data: `firmware/controllers/actuators/idle_state.txt`.
- Lua: `setIdleAdd`, `setParkNeutral` in `firmware/controllers/lua/lua_hooks.cpp`.
