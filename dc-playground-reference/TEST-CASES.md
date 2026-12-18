# Physics test cases — DC Playground (frame of reference)

The 2D bench locks its laws with an analytic test suite (`client/src/sim.test.ts`, `bun test`, 19/19 passing 2026-12-18). The Godot build must pass equivalents of these before any component is approved into the asset pack. Expected values below are the verified 2D numbers.

## Solver core
1. **Ohm / divider:** 12 V across 100 Ω + 200 Ω series → node at 8.0 V, current 40 mA.
2. **Parallel currents:** 12 V across 60 Ω ∥ 40 Ω → branch currents 0.20 A and 0.30 A, total 0.50 A.
3. **Kirchhoff:** sum of currents at every node = 0 within solver tolerance, any preset.
4. **RC time constant:** capacitor charges to 63.2% of supply at t = RC.
5. **RL time constant:** inductor current reaches 63.2% of final at t = L/R.

## Wires (real copper)
6. **AWG table:** resistance per length matches standard copper AWG values (22–4 AWG).
7. **Routed length:** length derives from routed path (2D: 1 grid square = 1 inch; 3D: true routed distance). Longer route = more resistance, no manual length setting.
8. **Voltage drop:** headlight wire 14 AWG → 7.8 mV drop; same wire at 22 AWG → 49 mV drop and over-ampacity warning fires.
9. **Melt-open:** sustained over-ampacity heats wire to failure; circuit opens.

## Transformer
10. **AC ratio:** 220 V AC into 20:1 → ≈10.9 V RMS secondary under headlight load; headlight ≈4.4 A, lit 100%.
11. **DC blocking:** DC into primary → core saturates, secondary ≈0.002 V RMS (effectively zero), primary heats and eventually cooks open. No indefinite DC transfer.
12. **No false saturation:** AC switch-on inrush must not trip the saturation warning (regression-tested every frame in 2D).

## Protection & supply
13. **ATO fuse curve:** 110% of rating carries indefinitely; 135% blows ≈1 min; 200% blows ≈5 s; high overload shape ≈1.0 s at 2×, 0.13 s at 5×, 30 ms at 10×.
14. **DC supply CV/CC:** at current limit, supply folds back voltage to hold set current; no 150 A into a 12 V short.

## Failure models
15. **LED reverse:** reverse voltage beyond breakdown kills the LED (does not survive 220 V backwards).
16. **Relay kickback:** coil switch-off spikes >30 V bare; freewheel diode clamps it.
17. **Motor:** stall current and no-load speed match back-EMF model; generator mode (3D): spun shaft produces voltage proportional to speed.
18. **Battery sag:** terminal voltage sags under load per internal resistance; starter vs deep-cycle vs small cell sag/capacity differ honestly.
19. **Capacitor:** venting on overvoltage/reverse polarity; no silent survival.

## Bench behavior
20. **RMS labels:** AC bench labels show RMS (headlight ~4.4 A beside ~10.9 V), never signed near-zero averages.
21. **Presets clean:** all presets and starter bench simulate warning-free.
22. **Save/library:** saved bench and library entries survive updates; loading over unsaved work asks first.
