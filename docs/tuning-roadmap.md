# Tuning roadmap

The plan from first start to boost, in order. Checked items are done.

- [x] **IAT wiring** (2026-11-13)
- [x] **Wideband wiring** (2026-11-13)
- [x] **Resolve the no-start** (battery, then ignition timing)
- [x] **Calibrate and verify**
  - [x] IAT on the GM calibration, reads ambient
  - [x] AFR calibration and EGO settings
  - [x] AFR matches the gauge at idle
  - [x] AFR matches the gauge off idle (steady ~1,900 rpm, 2026-12-15)
- [x] **Ignition timing check** (2026-12-13, Trigger Angle -19, CAS paint-marked)
  - [ ] Recheck at ~3,000 rpm
- [ ] **Fuel pressure.** Not verified at idle. Refit a gauge that seals, or use a rail test port: idle with the regulator vacuum line on (expect ~8–10 psi below base), then off and plugged (should return to base)
- [ ] **Idle and drivability**
  - [x] Idle hunt fixed (timing correction curve)
  - [x] Idle fuel ~14.0–14.2 warm
  - [x] Idle screw set: 950 rpm at about 30% idle valve duty (2026-12-15)
  - [ ] Injector dead times checked against purple-top data
  - [ ] Warm-up enrichment (mixture read lean of target between ~120 and 160°F) and afterstart enrichment
  - [x] Hot restart without throttle (Cranking RPM 700 → 400, 2026-12-15)
- [ ] **Fix the voltage drop in the switched engine feed** (found 2026-12-15; see [open-issues.md](open-issues.md))
- [ ] **VE table.** Free-rev cells are within a few percent of target from idle to 3,000 rpm (2026-12-15). Next: gentle **off-boost** driving at light throttle and cruise, corrected from logs. The overboost cut sits at 115 kPa as a guard while this is done
- [ ] **Safety sensors and protections.** Oil pressure and second coolant temp into the ECU, with timing pull or boost cut on low oil pressure or high coolant temp
- [ ] **Boost leak test** before adding boost. Pressurize the intake through the turbo inlet with shop air to about 15–20 psi (a PVC cap with a tire valve works)
- [ ] **Before first boost:** review the spark table's boost rows, set the overboost cut to ~170 kPa (it is at 115 kPa for no-boost driving), deal with the VICS butterflies
- [ ] **First boost on spring pressure.** Log peak MAP; MAP minus about 101 kPa gives the true spring pressure. Log injector duty
- [ ] **Boost solenoid.** Closed-loop boost control, only after low-end fuel and spark are stable. Not needed for the current goal

## Guard rails

- No boost until the base tune, fuel pressure and safety checks above are done.
- First drives: light throttle, under about 3,500 rpm and under about 90 kPa MAP, with a log running. The spark table has never been tested under load.
- Tune fuel only when fully warm.
- Injector duty decides how much boost is safe on the current injectors.
- Timing stays conservative, most of all around peak torque.
