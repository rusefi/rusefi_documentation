# Idle Controller States

rusEFI's idle controller puts the engine in one of five states: Cranking, after-start taper, Idling, Coasting or Running. Idle detection picks the state from the throttle (or pedal), RPM, vehicle speed, the clutch and how far the after-start taper has run. The state decides what idle control does: closed loop works only while Idling. These are the idle controller's own states; engine states in general, and the Engine State Machine feature, are other ideas (see Related).

## The five idle states

The five idle states are Cranking, after-start taper, Idling, Coasting and Running, and each one tells idle control what to do. ECUs split operation into states like these so that they never run two controls that work against each other, such as holding idle RPM while the car drives the engine with the throttle closed.

In rusEFI, the open-loop position is the base idle position from tables and adders, without comparing RPM with the target. Two closed loops compare RPM with the target RPM: closed loop on air adds a correction to the open-loop position, and closed loop on timing adds or removes ignition advance.

| State | What idle control does |
|---|---|
| Cranking | Holds the valve at the cranking position from **Cranking Air Amount vs CLT**. |
| After-start taper | Blends the valve from the cranking position to the running position. No closed loop. |
| Idling | Open-loop position, plus closed-loop correction on air and timing when enabled. |
| Coasting | No closed loop. With **Separate coasting idle table** on, the valve follows **Coasting Idle position**. |
| Running | Open-loop position only, no closed loop. |

The fuel while cranking and after start is in the Cranking menu: see [Cranking](Cranking).

## Idle detection

Idle detection is how rusEFI picks the state. It checks these conditions in this order, and the first one that is true sets the state:

1. The engine has not reached **Cranking RPM limit** since it started turning: Cranking. A dip below that RPM while running does not count.
2. The throttle (or pedal) sensor has an error: Running.
3. The throttle is above **TPS threshold**: Running. When an accelerator pedal sensor is set up, rusEFI checks the pedal instead.
4. The coasting flag is set (see RPM upper limit and hysteresis below), the clutch is not pressed and the taper has ended: Coasting.
5. **Max vehicle speed** is not 0, the car is faster than it and the clutch is not pressed: Running.
6. The taper has not ended: after-start taper.
7. Otherwise: Idling.

<figure markdown="span">
  [![The engine goes from Cranking through the after-start taper to Idling; opening the throttle gives Running, closing it gives Idling or Coasting, and Coasting ends below the back-to-idle line.](Images/figures/idle-states-light.svg#gh-light-mode-only){ width="720" }](Images/figures/idle-states-light.svg)
  [![The engine goes from Cranking through the after-start taper to Idling; opening the throttle gives Running, closing it gives Idling or Coasting, and Coasting ends below the back-to-idle line.](Images/figures/idle-states-dark.svg#gh-dark-mode-only){ width="720" }](Images/figures/idle-states-light.svg)
  <figcaption>The usual path through the idle states, with the clutch released. rusEFI picks the state at every update: the throttle above TPS threshold gives Running from any state except Cranking.</figcaption>
</figure>

Example: the target is 800 RPM, the leave-idle line is at 1100 RPM, **TPS threshold** is 3%, the taper is over and the clutch is released. With the throttle closed, the car standing and the engine at 900 RPM, checks 1 to 6 are all false, so the state is Idling. Rolling in gear at 1500 RPM with the throttle closed, check 4 is true, so the state is Coasting. Open the throttle to 4% and check 3 makes it Running at any RPM. With **Cranking RPM limit** at 500, the engine is Cranking until RPM first reaches 500; after that it does not go back to Cranking until it stops.

The numbers in the examples only show the arithmetic; they are not settings to use.

The clutch counts as pressed when the **Clutch Down input** is on. When no **Clutch Down input** is set, a [Lua script](Lua-Scripting) can report it with `setClutchDownState` instead. Then, with the throttle closed and the taper over, the state is Idling at any RPM and vehicle speed. For example, after the taper, with the clutch pressed and the throttle closed, an engine at 2000 RPM in a car rolling at 50 km/h is Idling, because checks 4 and 5 both need the clutch released.

## After-start taper

The after-start taper is the time after the engine starts when rusEFI blends the idle valve from the cranking position to the running position. The taper ends when rusEFI's count since the engine started cranking reaches the value of **Idle After Start (Crank-to-Run) Taper vs CLT** for the coolant temperature. The count starts with cranking, so long cranking uses up part of the taper, and it starts again from zero when the engine stops. During the taper the engine is never Coasting, and closed loop does not work.

## RPM upper limit and hysteresis

Two switching points with a gap between them are called hysteresis. A thermostat uses them so that the heater does not switch on and off all the time.

In rusEFI, **RPM upper limit** sets two RPM lines above the target RPM: the engine leaves idle above the higher line and comes back to idle below the lower one. The gap stops idle detection from switching back and forth when RPM hovers near one line.

`leave idle above: target + 1.5 × RPM upper limit`

`back to idle below: target + RPM upper limit`

For check 4, rusEFI keeps a coasting flag. Whenever idle detection gets past check 3, RPM above the leave-idle line sets the flag and RPM below the back-to-idle line clears it; between the two lines the flag keeps its last value. So while the throttle stays closed, the clutch released and the taper over, the state becomes Coasting above the leave-idle line and stays Coasting until RPM falls below the back-to-idle line. In **View > idle_state**, the indicator `looksLikeCoasting` shows this flag, not the state. With the clutch pressed instead, it comes on above the leave-idle line while the state stays Idling.

Example: with target 800 and **RPM upper limit** 200, the engine leaves idle above 800 + 1.5 × 200 = 1100 RPM and comes back below 800 + 200 = 1000 RPM.

<figure markdown="span">
  [![RPM over time with three lines; rusEFI leaves idle above target + 1.5 x RPM upper limit and returns below target + RPM upper limit.](Images/figures/idle-thresholds-light.svg#gh-light-mode-only){ width="720" }](Images/figures/idle-thresholds-light.svg)
  [![RPM over time with three lines; rusEFI leaves idle above target + 1.5 x RPM upper limit and returns below target + RPM upper limit.](Images/figures/idle-thresholds-dark.svg#gh-dark-mode-only){ width="720" }](Images/figures/idle-thresholds-light.svg)
  <figcaption>With the throttle closed, rusEFI leaves idle above target + 1.5 x RPM upper limit and comes back only below target + RPM upper limit, so in the gap between the two lines the engine stays Coasting. Example values: target 800, RPM upper limit 200, RPM deadzone 50; the RPM trace is an example, not a measurement.</figcaption>
</figure>

In the figure the engine idles inside the **RPM deadzone** band around the target, where closed loop makes no change. The throttle opens above **TPS threshold**, so the state is Running. It closes with RPM above the leave-idle line, so the state is Coasting, and it stays Coasting as RPM falls through that line. Below the back-to-idle line the state is Idling, and closed loop works again.

## Closed loop only while Idling

Closed loop only while Idling means that both closed loops, on air and on timing, work only in the Idling state. An idle controller must not try to hold the target while the car rolls in gear with the throttle closed: RPM is then above the idle target, and the controller would close the valve to pull RPM down.

In rusEFI, when the engine leaves Idling, rusEFI sets the air correction to zero. It also clears the stored I and D terms of the PID (proportional-integral-derivative controller: P reacts to the error now, I to the error added up over time, D to how fast it is changing). This is because a positive correction could stop the engine returning to idle, and old terms would act much later, when the throttle closes. The timing loop is reset too, whenever the engine is not Idling. When the engine is Idling again, closed loop on air starts gently: rusEFI fades the error in over one second.

Example: while Idling, closed loop on air adds 3% to the open-loop position. You open the throttle above **TPS threshold**: the state is Running, the correction is 0, and the valve gets the open-loop position alone.

## Where to see it in rusEFI tuner

- Indicator **Idling**: on while Idling and during the after-start taper. Indicator **Coasting**: on while Coasting.
- **View > idle_state**: live data, with indicators for the conditions above except **TPS threshold** and the clutch (such as `looksLikeCoasting`) and graphs of the target and both RPM lines. Log names start with `Idle:`.

## Related

- [Idle Control](Idle-Control) and [Idle Control Basics](Idle-Control-Basics): the idle settings, including **Idle Detection Thresholds**.
- [Open and closed loop](Open-And-Closed-Loop): what closed-loop correction does.
- [Cranking](Cranking): cranking fuel and after-start enrichment.
- [Engine state machine](Engine-State-Machine): optional, wider engine states built on these idle states.

## Technical sources

- `firmware/controllers/actuators/idle_thread.cpp` (`determinePhase`, `getTargetRpm`, `getCrankingTaperFraction`, `getClosedLoop`, `getIdleTimingAdjustment`), `idle_thread.h` (`Phase`), `idle_state.txt`.
- `firmware/controllers/engine_cycle/rpm_calculator.cpp`; `getClutchDownState` in `firmware/controllers/algo/engine.cpp`.
- Settings: `cranking.rpm`, `idlePidDeactivationTpsThreshold`, `idlePidRpmUpperLimit`, `idlePidRpmDeadZone`, `maxIdleVss`, `afterCrankingIACtaperDuration`, `clutchDownPin`.
