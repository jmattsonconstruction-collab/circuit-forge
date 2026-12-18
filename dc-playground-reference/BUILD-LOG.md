# 3D DC playground circuit sim

Goal ID: goal_c368baf3c7f9
Goal slug: 3d-dc-playground-circuit-sim

## Description
Grow the Electrical Circuits sim into a 3D DC playground: real-size parts, snap-to terminals, routed wires with gauge and true length, driven by the proven 2D solver. Niche is real-world DIY wiring — headlight bypasses, bad grounds, trailer and camper circuits — the projects other sims can't replicate. Benchcraft stays untouched; this grows its own 3D shell around the settled physics.

## Build log (Jayde, 2026-12-18: log every completed task here; keep an up-to-date done / not-done record)

### Done
- 2026-12-18: 2D bench save/library (named saves, load/overwrite/duplicate/rename/delete, unsaved-changes dot).
- 2026-12-18: Physics audit — core solver sound (real MNA), gaps found: zero-resistance wires, transformer passing DC, AC bench labels lying, no supply current limit, wrong fuse curve, missing failure models.
- 2026-12-18: Physics fix in audit order, verified 19/19 analytic tests: RMS bench labels; transformer magnetizing branch + saturation (DC blocks, primary cooks); real copper wires (gauge 22–4 AWG selectable, length from routed grid distance at 1 square = 1 inch, voltage drop/heat/ampacity/melt-open); ATO fuse curve; DC supply CV/CC current limit; LED reverse death, relay/motor kickback + freewheel clamp, welded contacts, vented caps, cooked parts, tripped breaker, blown meter fuse. Permanent test suite `client/src/sim.test.ts` (`bun test`). Saved bench/library preserved.

### Locked decisions (2026-12-18 voice call)
- Wire length is NOT selectable — derived from routed distance on the grid; 1 grid square = 1 inch, labeled on bench. Gauge selectable per wire.
- 3D goal: grow own 3D shell around settled 2D solver; Benchcraft untouched.
- Scale: big parts scale UP to honest relative size (battery etc.); small parts stay tappable. Few enough components to do honest scale.
- Connector work: toggleable close-up animation — zoom in, alligator clip heat sink, solder flows. Off = instant snap. Never simulate the labor itself.
- Crossed polarity + run = spark show, then honest per-component failure.
- DC motor logic both ways: powered spins, spun generates (wind turbine).
- Magnetism: magnets of various sizes, honest field physics — perpetual magnet motor finds its resting point and teaches why.
- Battery types: starter vs deep-cycle vs small cells, each with own capacity/sag/discharge behavior.
- Hover tips in both benches: where each part shines and where it sucks, accurately.

### Not done yet
- 3D shell itself (terminals, snap-to, routed 3D wires, real-size models).
- Motor generator mode in sim (spin-to-power input).
- Magnets / field physics.
- Battery types beyond current single model.
- Spark show on crossed polarity.
- Solder close-up animation (3D).
- Hover-tip shines/sucks pass on existing 2D parts.
- Jayde hand/phone test of drag-fade info panel (from 2026-12-17).
