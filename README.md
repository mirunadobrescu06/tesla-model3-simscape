# Tesla Model 3 – electrical system & drivetrain in Simscape

I wanted to understand what actually happens inside an EV when you plug it in, and when you brake. So I picked the car with the most public data (Tesla Model 3 Long Range, 2021) and rebuilt its main power system in Simulink/Simscape.

It's not a 1:1 copy of the real car (Tesla doesn't publish schematics), but every value in here comes from the owner's manual, teardowns, or a hand calculation, and the simulation results match my hand checks.

**Built with:** MATLAB/Simulink, Simscape, Simscape Electrical, Simscape Driveline

---

## What's modelled

**Charging side**
- **HV battery:** [96s46p pack of 2170 cells, ~357 V nominal](https://ev-database.org/car/1321/Tesla-Model-3-Long-Range-AWD), [~230 Ah](https://cleantechnica.com/2018/07/08/tesla-model-3-chevy-bolt-battery-packs-examined), modelled with a table-based battery (open-circuit voltage vs. state of charge + 0.05 Ω internal resistance)
- **CC-CV charger:** a MATLAB Function block that charges at 30 A ([~11 kW, like a 3-phase AC charger](https://ev-database.org/car/1321/Tesla-Model-3-Long-Range-AWD)) until the pack reaches 400 V, then holds the voltage and lets the current taper
- **["Penthouse"](https://static.nhtsa.gov/odi/tsbs/2019/MC-10168252-9999.pdf):** main contactor, precharge contactor + 100 Ω resistor, and a 1 mF DC-link capacitor, with a timed closing sequence
- **DC-DC converter + low-voltage side:** steps the HV bus down to 16 V to keep a [15.5 V / 6.9 Ah Li-ion battery](https://service.tesla.com/docs/Model3/ServiceManual/en-us/GUID-8CBDB47F-0D3A-4827-AB98-982A92234D79.html) and ~300 W of loads (BMS, pumps, computer) alive

**Drive side**
- **Rear motor:** system-level motor + inverter, [340 N·m / 194 kW](https://www.tesla.com/OWNERSMANUAL/2017_2023_model3/en_cn/GUID-E414862C-CFA1-4A0B-9548-BE21C32CAA58.html) torque-speed envelope, 95% efficiency
- **Single-speed gearbox:** [9.03:1](https://www.tesla.com/ownersmanual/model3/en_mo/GUID-E414862C-CFA1-4A0B-9548-BE21C32CAA58.html)
- **Tyre + vehicle body:** [235/45R18 tyre](https://www.tesla.com/ownersmanual/model3/en_cn/GUID-FDDB10EF-FFA9-46EB-B8CC-03614AE92B6B.html) (0.334 m radius), 1752 kg, [Cd 0.23](https://insideevs.com/news/684644/new-model-3-is-tesla-most-aerodynamic-car-ever-cd-0-219/)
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
