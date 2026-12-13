# Tesla Model 3 – electrical system & drivetrain in Simscape

I wanted to understand what actually happens inside an EV when you plug it in, and when you brake. So I picked the car with the most public data (Tesla Model 3 Long Range, 2021-ish) and rebuilt its main power system in Simulink/Simscape, one block at a time.

It's not a 1:1 copy of the real car (Tesla doesn't publish schematics), but every value in here comes from the owner's manual, teardowns, or a hand calculation, and the simulation results match my hand checks.

**Built with:** MATLAB/Simulink, Simscape, Simscape Electrical, Simscape Driveline

---

## What's modelled

**Charging side**
- **HV battery:** 96s46p pack of 2170 cells, ~357 V nominal, ~230 Ah, modelled with a table-based battery (open-circuit voltage vs. state of charge + 0.05 Ω internal resistance)
- **CC-CV charger:** a MATLAB Function block that charges at 30 A (~11 kW, like a 3-phase AC charger) until the pack reaches 400 V, then holds the voltage and lets the current taper
- **"Penthouse":** main contactor, precharge contactor + 100 Ω resistor, and a 1 mF DC-link capacitor, with a timed closing sequence
- **DC-DC converter + low-voltage side:** steps the HV bus down to 16 V to keep a 15.5 V / 6.9 Ah Li-ion battery and ~300 W of loads (BMS, pumps, computer) alive

**Drive side**
- **Rear motor:** system-level motor + inverter, 340 N·m / 194 kW torque-speed envelope, 95% efficiency
- **Single-speed gearbox:** 9.03:1
- **Tyre + vehicle body:** 235/45R18 tyre (0.334 m radius), 1752 kg, Cd 0.23
- **Driver model:** PI controller following a speed profile (0 → 100 km/h → cruise → stop)
- **Regen braking:** negative torque request turns the motor into a generator and pushes current back into the pack
- **Brake blending:** regen is capped, and a disc brake takes over the rest and holds the car at standstill

## Files

| File | What it adds |
|---|---|
| `tesla_v1.slx` | Battery charged by a constant current |
| `tesla_v2.slx` | CC-CV charging logic |
| `tesla_v3.slx` | Contactors, precharge circuit, DC-link capacitor |
| `tesla_v4.slx` | DC-DC converter and 12 V side |
| `tesla_drive_v1.slx` | Motor, gearbox, tyre, vehicle body (fixed torque) |
| `tesla_drive_v2.slx` | Speed-following driver + regen braking |
| `tesla_drive_v3.slx` | Friction brakes + brake blending |

To run: open any `.slx`, hit **Run**, and open the scopes. Charging models run for 3600 s (or 25000 s to see a full charge); drive models run for 45 s.

## Results (and checking them by hand)

The part I enjoyed most was checking whether the simulation actually made sense.

**Precharge**
- Capacitor charges along an RC curve (τ = 100 Ω × 1 mF = 0.1 s), full after ~0.5 s
- Peak precharge current: 341 V / 100 Ω ≈ **3.4 A** (sim: 3.4 A ✓)
- Closing the main contactor *without* precharge: 341 V / 0.05 Ω ≈ **6800 A** spike. This is why every EV has a precharge circuit.

**Charging**
- Terminal voltage sits above open-circuit voltage by I × R: 341 + 28.5 × 0.05 ≈ **342.4 V** (sim ✓)
- DC-DC draws 300 W / 0.95 / 342 V ≈ **0.9 A** from the pack (sim ≈ 0.8 A ✓)

**Driving (0 → 100 km/h in 10 s, brake to 0 in 8 s)**
- Peak battery current while accelerating: ~148 kW at the wheels → **~490 A** (sim ✓)
- Pack voltage sag: 341 − 490 × 0.05 ≈ **316.5 V** (sim ✓)
- Regen while braking: **~400 A back into the pack**, voltage up to ~361 V (sim ✓)
- Braking at 3.5 m/s² needs ~225 N·m at the motor, so regen alone can stop the car in that profile

## Simplifications / things that aren't real (yet)

- Rear-wheel drive only (the real LR AWD has a second induction motor at the front)
- One tyre block stands in for the whole rear axle
- Battery is one lumped pack, not 4416 individual cells, and there's no thermal model yet
- The charger is an ideal controlled current source, not a real PFC + DC-DC stage
- Some values are estimates (cell OCV curve, internal resistance, CG height, motor inertia)

## Bugs I hit (so you don't have to)

- **Car drove backwards:** the Simple Gear block reverses direction by default
- **Algebraic loop:** the charger reads the voltage that its own current changes. Fixed with a first-order filter on the Simulink-PS converter and a Memory block.
- **840 A into the DC-DC:** wrong output voltage reference. The converter tried to force the 12 V battery way above its voltage.
- **Battery "full" after 72 s:** capacity unit was wrong

## Next steps

- Thermal model of the pack + coolant loop
- Front induction motor (AWD)
- Pyro fuse that trips on overcurrent
- Run a full WLTP drive cycle and compare energy use with the real car's ~150 Wh/km

## Sources

- Tesla Model 3 Owner's Manual (specifications: brakes, gearbox, LV battery, motor types)
- Tesla Model 3 Service Manual (penthouse / power conversion system layout)
- Argonne National Laboratory Model 3 test data (motor, pack layout)
- Jack Rickard's Model 3 battery teardown (cell mass, capacity, 96s46p)
- ev-database.org (pack voltage and capacity)
