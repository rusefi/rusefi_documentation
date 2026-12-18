# Idle Control Basics

> **Caution.** If you are tuning an engine for the first time, work with an experienced tuner. Wrong idle settings can make the engine stall or idle too high.

This page explains how idle control works, in plain words. It does not teach tuning. The settings, and how each step works in detail, are on [Idle Control](Idle-Control).

## What idle control does

Idle control holds engine RPM steady when your foot is off the throttle. Idle RPM depends on fuel, timing and air. In rusEFI, idle control sets how far an idle valve, or the electronic throttle itself, is open, and it can also adjust ignition timing.

## How rusEFI holds idle

1. **Target.** rusEFI picks a target RPM from coolant temperature, with the curve **Idle Target RPM from CLT**: a cold engine idles higher. With the A/C on, **A/C RPM target** can raise the target. For example, the curve gives 1000 RPM at 20 °C and 800 RPM at 90 °C, and **A/C RPM target** is 900. Then the target is 1000 RPM at 20 °C and 800 RPM at 90 °C, or 900 RPM at 90 °C with the A/C on. The numbers in the examples only show the arithmetic; they are not settings to use.
2. **Idling or not.** From the throttle, RPM, vehicle speed and the clutch, rusEFI decides whether the engine is **Idling**, **Coasting** or Running, which here means off idle, for example with the throttle open. Coasting means RPM is well above the target while the throttle is closed, the clutch is released and the after-start blend (item 7) is over. With a target of 800 RPM and **RPM upper limit** at 200, Coasting starts above 1100 RPM and lasts until RPM falls below 1000. See [Idle controller states](Idle-Controller-States).
3. **Open loop.** rusEFI looks up a base valve position in the table **Idle Position from CLT vs Idle Target RPM**, by coolant temperature and target. It adjusts this position for the A/C, the fans, Park or Neutral, a [Lua script](Lua-Scripting) (a script that can add air) and the dashpot (extra air after you lift off the throttle, see item 8). Open loop does not compare RPM with the target. rusEFI calculates it whether the engine is **Idling**, **Coasting** or Running. For example, 30% from the table, plus 5% for the A/C and 2% for a fan, gives 37%.
4. **Closed loop** (optional). While the engine is **Idling**, rusEFI compares the real RPM with the target and corrects the valve position to close the gap. This correction comes from a PID controller (proportional-integral-derivative: it reacts to how far RPM is from the target now, how much it has been off over time, and how fast that gap is changing). By default only open loop is on. Open loop alone cannot correct RPM that is off the target, and too strong a closed-loop correction makes RPM swing up and down. See [Open and closed loop](Open-And-Closed-Loop).
5. **Timing** (optional). While the engine is **Idling**, a second PID controller can also compare RPM with the target and add or remove ignition advance to close the gap.
6. **Valve.** The result, the idle position from 0 to 100%, goes to the idle valve or the electronic throttle.
7. **Starting.** While cranking, the valve holds a separate cranking position from **Cranking Air Amount vs CLT**. After start, rusEFI blends to the open-loop position of item 3, and closed loop waits until this blend ends.
8. **Return to idle.** When you lift off the throttle, the dashpot can hold some extra air for a moment and then let it fade out, like a slow pedal release, to help avoid stalls.

<figure markdown="1">

```mermaid
---
config:
  flowchart:
    wrappingWidth: 400
---
flowchart TD
    clt(["Coolant temperature"])
    ac(["A/C request"])
    target["<b>1. Target RPM</b><br><code>Idle Target RPM from CLT</code><br>or <code>A/C RPM target</code>, if higher"]
    inputs(["Throttle or pedal, RPM,<br>vehicle speed, clutch"])
    detect["<b>2. Idle detection</b><br>Idling, Coasting or Running"]
    open["<b>3. Open-loop position</b><br><code>Idle Position from CLT</code><br><code>vs Idle Target RPM</code><br>+ A/C, fans, Park/Neutral,<br>Lua, dashpot"]
    pid["<b>4. Closed loop on air</b><br>optional<br>PID: RPM vs target"]
    timing["<b>5. Closed loop on timing</b><br>optional<br>PID: RPM vs target"]
    sum(("+"))
    out["<b>6. Idle position, 0-100%</b>"]
    valve(["Idle valve or<br>electronic throttle"])
    ign(["Ignition advance"])

    clt --> target
    ac --> target
    target --> detect
    inputs --> detect
    clt --> open
    target --> open
    detect -->|any state| open
    detect -->|Idling| pid
    detect -->|Idling| timing
    open --> sum
    pid --> sum
    sum --> out
    out --> valve
    timing --> ign

    classDef ecu stroke:#F15A24,stroke-width:2px
    class target,detect,open,pid,timing,out ecu
```

<figcaption>Steps 1-6 match the list above. Closed loop works only while Idling and compares RPM with the target.</figcaption>
</figure>

## Idle valve types

| Type | How rusEFI drives it |
|---|---|
| Solenoid valve | a coil pulsed on and off (PWM); the idle position is the share of time the coil is on |
| Double solenoid valve | rests in the middle; one coil opens it more, the other closes it more |
| [Stepper valve](Stepper-Motor) | a small motor that moves in steps; the idle position is a percent of the total steps. rusEFI drives it in one of three ways, each with different hardware: a stepper driver chip, two H-bridges (one driver for each coil), or four ECU outputs |
| DC motor idle valve | a small motor with a position sensor, driven by an H-bridge |
| [Electronic throttle](Electronic-Throttle-Body) | no separate valve: the throttle itself opens a little |

## Where to see it in rusEFI tuner

- **Idle** menu in the Tuning tab: idle settings, tables and curves. The valve position while cranking is in the **Cranking** menu.
- **Idling** and **Coasting** indicators: on while the engine is Idling or Coasting. **Idling** is also on just after start, while rusEFI still blends from the cranking position.

For help with your engine, work with an experienced tuner.
