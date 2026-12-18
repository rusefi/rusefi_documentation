# Open And Closed Loop

Open loop and closed loop are two ways an engine control unit drives an actuator, such as an idle valve or a boost solenoid. Open loop sets the output from a table and does not check the result. Closed loop measures the result, compares it with a target and corrects the output. In rusEFI, closed loop for idle, boost, the electronic throttle, VVT, the alternator and fuel pump pressure works on top of open loop: an open-loop part gives the base output, and closed loop adds a correction.

## Open loop

Open loop sets the output without feedback: it never checks what the engine does with it. Because nothing measures the result, open loop cannot correct its own errors, and it cannot react when something outside the controller changes. An open-loop boost table, for example, cannot correct for altitude or a change of load, so the same solenoid duty can give different boost high in the mountains.

In rusEFI, the open-loop part of idle control is the open-loop position, a table plus adders, and in the default **Idle control mode**, **Open Loop**, it is the whole result. See [Idle Control](Idle-Control#open-loop-position).

## Closed loop

Closed loop measures the value it controls and changes the output until that value matches a target. The target is also called the setpoint. The difference between the target and the measured value is the error.

`error = target - measured value`

Cruise control in a car is the everyday example. On a hill the speed drops below the set speed, so the controller gives the engine more power until the speed is back. Something from outside that pushes the result away from the target, like the hill, is called a disturbance. Correcting it, called disturbance rejection, is one of the advantages of closed loop over open loop.

Example: the target is 800 RPM. At 700 RPM the error is 800 - 700 = +100 RPM: the engine needs more air. At 850 RPM the error is -50 RPM: it needs less.

The examples on this page use idle control and round numbers. The numbers only show the arithmetic; they are not settings to use.

In rusEFI, idle control works the same way: RPM takes the place of road speed, the idle valve the place of engine power, and a load such as the A/C compressor the place of the hill. One difference: the rusEFI PID (proportional-integral-derivative controller, a common kind of closed-loop controller; see [P, I and D factors](#p-i-and-d-factors)) does not set the valve by itself, it corrects the open-loop position (next section).

## Open loop plus closed loop

Open loop plus closed loop means that the open-loop part gives a best estimate of the output and closed loop corrects what is left. The open-loop part is also called feedforward. The two parts help each other. The open-loop part does not react to the measured value, so it cannot make the system swing, and closed loop only has to remove the difference that remains.

`output = open-loop output + closed-loop correction`

Example: the idle table gives 30% and RPM is a little low, so the PID adds 4%: the valve gets 34%. When RPM is a little high, the correction is negative: a correction of -2% gives 28%.

<figure markdown="span">
  [![Inside the rusEFI ECU an open-loop table gives a base output and a PID adds a correction from the error between target and measured value.](Images/figures/closed-loop-light.svg#gh-light-mode-only){ width="720" }](Images/figures/closed-loop-light.svg)
  [![Inside the rusEFI ECU an open-loop table gives a base output and a PID adds a correction from the error between target and measured value.](Images/figures/closed-loop-dark.svg#gh-dark-mode-only){ width="720" }](Images/figures/closed-loop-light.svg)
  <figcaption>Open loop gives a base output from a table. Closed loop compares the target with the measured value and adds a correction. The dashed line is the feedback.</figcaption>
</figure>

In rusEFI, idle and the controls in [Where rusEFI uses it](#where-rusefi-uses-it) work this way: the output is the open-loop part plus the closed-loop correction. For idle, with closed loop off, the open-loop part works by itself.

## P, I and D factors

The **P-factor**, **I-factor** and **D-factor** set how strongly a PID controller reacts to the error, each in its own way. P reacts to the error now, I to the error added up over time, and D to how fast the error is changing. The controller adds the three results, called terms, to make its correction.

`idle PID output = P + I + D`

The examples in this section use a target of 800 RPM and an engine at 700 RPM, so the error is 100 RPM.

**P-factor** (proportional gain) scales the error as it is right now: twice the error gives twice the correction.

`P = P-factor × error`

With a **P-factor** of 0.05, P = 0.05 × 100 = 5% more valve opening, so with the idle table at 30% the valve gets 35%. Above the target the error turns negative: at 820 RPM it is -20 RPM, P = 0.05 × (-20) = -1%, and the valve gets 29%. As RPM climbs toward the target, the error shrinks and P shrinks with it: at 780 RPM the error is 20 RPM and P is only 1%. This is why P alone stops short of the target whenever holding it needs a correction: P needs an error to make any correction at all. A larger **P-factor** reacts harder, but too much makes RPM swing around the target.

**I-factor** (integral gain) adds up the error over time. While any error remains, I keeps changing, so it removes the error that P leaves.

`I grows by I-factor × error every second`

With an **I-factor** of 0.02 and 20 RPM of error left, I grows by 0.02 × 20 = 0.4% per second. As the error shrinks, I grows more slowly, and once the error is gone it stops growing and keeps its value. Too much **I-factor** makes RPM overshoot and swing. rusEFI tuner calls this term iTerm.

**D-factor** (derivative gain) reacts to how fast the error changes, which is a prediction of where the error is going a moment ahead.

`D = D-factor × change of the error per second`

When RPM climbs at 100 RPM per second, the error falls at the same rate, -100 RPM per second. With a **D-factor** of 0.01, D = 0.01 × (-100) = -1%: D takes away some opening while RPM rises fast, which slows the approach to the target. D damps the response, but it also reacts to noise in the measured value and can make the output jumpy. rusEFI tuner calls this term dTerm.

The figure puts the three terms together. RPM climbs from 700 toward 800, fast at first and slower near the target. P starts at 5% and falls with the error, and D is -1% at the start, while RPM climbs fastest, and returns to 0 as RPM levels off. I grows fastest at first and then more slowly. When the error is gone, P and D are 0, and I alone holds the correction: the error adds up to 100 RPM-seconds during the climb, so I = 0.02 × 100 = 2%.

<figure markdown="span">
  [![As RPM climbs from 700 to the 800 RPM target, P falls from 5% to 0, D goes from -1% to 0, and I grows to about 2% and holds.](Images/figures/pid-terms-light.svg#gh-light-mode-only){ width="720" }](Images/figures/pid-terms-light.svg)
  [![As RPM climbs from 700 to the 800 RPM target, P falls from 5% to 0, D goes from -1% to 0, and I grows to about 2% and holds.](Images/figures/pid-terms-dark.svg#gh-dark-mode-only){ width="720" }](Images/figures/pid-terms-light.svg)
  <figcaption>P falls with the error, D is negative while RPM climbs fast, and I keeps growing until the error is gone, then holds the correction. Example values: target 800 RPM, start 700 RPM, P-factor 0.05, I-factor 0.02, D-factor 0.01; the RPM curve is an example, not a measurement.</figcaption>
</figure>

In rusEFI, the same calculation runs for every PID controller on this page. For idle, **PID Extra for low RPM** makes the error count more while RPM is below the target: with 20%, an error of 100 RPM counts as 120 RPM. When closed loop on idle starts again, after the engine comes back to Idling, rusEFI fades the error in over one second, so the correction starts gently. A quarter of a second after the restart, an error of 100 RPM counts as 25 RPM, so P is 0.05 × 25 = 1.25% instead of 5%; after one second the error counts in full. The other examples on this page assume **PID Extra for low RPM** at 0, no restart in the last second and, outside [Dead zone](#dead-zone), **RPM deadzone** at 0.

## Dead zone

A dead zone (also called dead band) is a small range around the target where the controller makes no correction. Without one, the controller reacts to every small wobble of the measured value, and the output keeps moving back and forth around the target. This is called hunting.

Example: the target is 800 RPM and the dead zone is 50 RPM. From 750 to 850 RPM the controller does nothing; at 740 or 860 RPM it acts again.

In rusEFI, idle has a dead zone: **RPM deadzone**. Inside it, rusEFI does not update the PID and keeps the last idle correction as it is. For half a second after the A/C switches on or off, the dead zone is ignored, so closed loop can react to the change of load at once.

## Output limits (Min and Max)

Output limits keep the controller's output between a lowest and a highest value. They exist because a real actuator has limits of its own: a valve cannot open beyond fully open or close beyond fully closed.

In rusEFI, **Min** and **Max** limit what the PID adds. For idle, the correction stays between **Min** and **Max**, and the final valve position, open loop plus correction, stays between 0 and 100%.

Example: **Max** is 10% and P + I + D comes to 14%, so the correction is 10%; with a table value of 30% the valve gets 40%. With **Min** at -5%, a correction of -8% becomes -5%.

## Integral windup and iTerm limits

Integral windup is what happens when the I term keeps growing while the output is stuck at a limit. At the limit a bigger I changes nothing at the valve, but I keeps adding up the error. When the error finally reverses, the oversized I holds the output at the limit for a while, and the result overshoots. Common protections keep I between fixed bounds, or let I add up only once the measured value is close enough to the target.

Example, with the factors from the previous section and no D: the upper limit is 10%, and RPM stays 100 RPM below the target for 10 seconds. P is 5% and I grows by 2% per second, so P + I reaches the limit after 2.5 seconds, but I keeps climbing, up to 20%. Then RPM passes the target and the error becomes -50 RPM: P is -2.5% and I shrinks by only 1% per second. P + I stays above 10% until 17.5 seconds, so the valve stays at the limit for 7.5 seconds longer and RPM overshoots.

In rusEFI, **iTerm Min** and **iTerm Max** are such bounds: I never goes below **iTerm Min** or above **iTerm Max**. With **iTerm Max** at 6 in the example, I stops at 6% after 3 seconds. When RPM passes the target, P + I drops at once to -2.5 + 6 = 3.5%, so the valve starts to close straight away; while the error stays at -50 RPM, the correction keeps falling by 1% per second. The figure shows both cases.

<figure markdown="span">
  [![Without an iTerm limit, I winds up to 20% and the output stays at Max until 17.5 s; with iTerm Max 6, I stops at 6% and the output drops as soon as RPM passes the target.](Images/figures/integral-windup-light.svg#gh-light-mode-only){ width="720" }](Images/figures/integral-windup-light.svg)
  [![Without an iTerm limit, I winds up to 20% and the output stays at Max until 17.5 s; with iTerm Max 6, I stops at 6% and the output drops as soon as RPM passes the target.](Images/figures/integral-windup-dark.svg#gh-dark-mode-only){ width="720" }](Images/figures/integral-windup-light.svg)
  <figcaption>Without an iTerm limit, I keeps growing while the output is held at Max and keeps the valve there for 7.5 seconds after RPM passes the target. With iTerm Max 6, the valve starts to close at once. Example values: error +100 RPM, then -50 RPM; P-factor 0.05, I-factor 0.02, no D; Max 10%.</figcaption>
</figure>

## Where rusEFI uses it

- [Electronic throttle](Electronic-Throttle-Body), [boost](Boost-Control), [VVT](VVT), alternator and fuel pump pressure control each add an open-loop and a closed-loop part; for VVT the open-loop part is always 0.
- Idle does the same when **Idle control mode** is **Open Loop + Closed Loop** and the throttle (or pedal) sensor gives a valid reading, and only while the engine is Idling. When the engine leaves Idling, rusEFI sets the correction to zero and clears the stored I and D terms. See [Idle controller states](Idle-Controller-States).

## Where to see it in rusEFI tuner

For idle, three gauges show closed loop at work: **Idle PID error**, **Idle PID iTerm** and **Idle PID dTerm**. Watching the error and iTerm together shows I at work: with a positive **I-factor**, iTerm climbs while the error stays positive outside the **RPM deadzone**, and stops at **iTerm Max**. Boost and electronic throttle have the same set of gauges.

**Idle PID error** shows the error as the PID uses it, after the idle scaling in [P, I and D factors](#p-i-and-d-factors). With **PID Extra for low RPM** above 0 it is larger than target minus RPM while RPM is below the target, and during the one-second fade-in it is closer to 0. Inside the **RPM deadzone** the PID does not update, so the gauge keeps its last value.

## Related

- [Idle Control Basics](Idle-Control-Basics) and [Idle Control](Idle-Control): the idle settings.
- [Idle controller states](Idle-Controller-States): why closed loop works only while Idling.

## Technical sources

- PID: `firmware/util/math/efi_pid.cpp`, `efi_pid.h`; open plus closed loop: `firmware/controllers/closed_loop_controller.h`.
- Idle: `idle_thread.cpp`, `idle_thread.h`.
- Settings: `idleMode`, `idleRpmPid`, `idlerpmpid_iTermMin`, `idlerpmpid_iTermMax`, `idlePidRpmDeadZone`, `pidExtraForLowRpm`.
