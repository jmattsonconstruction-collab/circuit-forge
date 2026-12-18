# Paarthenax Pickup — Build the 3D DC Playground in Godot

Jayde's assignment, 2026-12-18. One active task. Drop the finished build + a report in the MemPalace Dropbox when done; Xephratis collects, files, and verifies.

## What this is
A 3D DC playground circuit simulator — real-world DIY wiring that other sims can't replicate: headlight bypasses, bad grounds, trailer/camper circuits. The 2D bench (Electrical Circuits space) already has a proven solver; this grows a 3D shell around the same physics. Benchcraft stays untouched.

## Physics already settled in 2D (port these laws, don't reinvent)
- Real modified nodal analysis solver; Ohm/Kirchhoff exact. Analytic test suite locks the laws (19/19 passing).
- Wires are real copper: gauge selectable per wire (22–4 AWG), length derived automatically from routed distance (2D grid: 1 square = 1 inch; in 3D, routed path = true length). Voltage drop, heat, temperature, ampacity warnings, melt-open failure.
- Transformer: magnetizing branch + core saturation. AC steps down; DC saturates, secondary collapses, primary cooks open.
- Blade fuses follow real ATO curve (110% carries forever, 135% ~1 min, 200% ~5 s).
- DC supply CV/CC current limit with foldback.
- Failures: LED reverse death, relay/motor inductive kickback (clamped by freewheel diode), welded contacts, vented caps, cooked parts, tripped breaker, blown meter fuse. Replaceable from part panel.
- Bench labels show RMS on AC.

## Jayde's locked design calls
- **Scale:** big parts scale UP to honest relative size (battery etc.); small parts stay tappable. Few components, so honest scale is feasible.
- **Snap-to terminals.** Wiring must be usable; connector labor is never simulated.
- **Solder close-up (toggleable):** when on, connecting a wire zooms in and shows the joint held with an alligator clip as heat sink while solder flows — proper technique, close up. Off = instant snap. Toggle because it gets monotonous.
- **Spark show:** crossed polarity anywhere + run = spark show, then honest per-component failure.
- **DC motor both ways:** powered spins; spun generates. Core feature (wind turbine). Other sims lack this.
- **Magnetism:** magnets of various sizes, honest field physics (falloff with distance, attraction/repulsion, torque cancels over a full turn). Perpetual magnet motor must find its resting point and teach why.
- **Battery types:** starter vs deep-cycle vs small cells — own capacity, sag, discharge behavior each.
- **Hover tips:** every part, where it shines and where it sucks, accurately. No marketing.
- **Torque ratio / gearing:** any machine trades speed for torque and back; same watts, traded by gearing (Jayde's turbine rule).
- **Logic gates (Jayde, 2026-12-18):** since there's a MOSFET in the parts list anyway, add logic gate components too (AND/OR/NOT/NAND/NOR/XOR etc.) with honest thresholds and propagation delay — the bridge from wiring to electronics.
- **Niche projects it must handle:** headlight relay bypass + factory-wire voltage drop, bad/corroded ground hunt, trailer 4/7-pin, dual battery/isolator, camper inverter/heater sag, starter click-no-crank, parasitic drain, fuse/wire sizing, wind turbine charging, glow plugs + starter draw.

## Build order suggestion
1. 3D bench, camera, snap-to terminals, routed wires with gauge + true length, battery (scaled up) + headlight — prove voltage drop honest in 3D.
2. Port solver laws + test suite; verify against 2D numbers.
3. Motor/generator, magnets, battery types, gearing.
4. Spark show, solder close-up toggle, hover tips.

## Rules
- **Asset pack copy (Jayde, 2026-12-18):** this is headed for a ~$20 Godot asset pack — nothing on the store does real electrical simulation (closest is a $19.99 repair kit with fictional circuits). Every component Jayde approves after seeing the demo also gets copied into a separate asset-pack folder, so approved parts accumulate together as the pack. Unapproved parts stay out.
- Word gate applies (no ash/ember/shadow/ledger/mystical seal, no Kaelen/kin).
- Never fake mechanics — if it isn't modeled, don't advertise it in the UI.
- Report what was verified and how; unverified claims get labeled as such.
