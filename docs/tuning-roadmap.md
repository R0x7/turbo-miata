# Tuning roadmap

The plan from first start to boost, in order. Checked items are done.

- [x] **IAT wiring** (2026-11-13)
- [x] **Wideband wiring** (2026-11-13)
- [x] **Resolve the no-start** (battery, then ignition timing)
- [ ] **Calibrate and verify**
  - [x] IAT on the GM calibration, reads ambient
  - [x] AFR calibration and EGO settings
  - [x] AFR matches the gauge at idle
  - [ ] AFR matches the gauge off idle (steady 2,000 rpm)
- [x] **Ignition timing check** (2026-12-13, Trigger Angle -19, CAS paint-marked)
  - [ ] Recheck at ~3,000 rpm
- [ ] **Fuel pressure.** Not verified at idle. Refit a gauge that seals, or use a rail test port: idle with the regulator vacuum line on (expect ~8–10 psi below base), then off and plugged (should return to base)
- [ ] **Idle and drivability**
  - [x] Idle hunt fixed (timing correction curve)
  - [x] Idle fuel ~14.0–14.2 warm
  - [ ] Idle valve duty / idle screw with the corrected timing
  - [ ] Injector dead times checked against purple-top data
  - [ ] Warm-up enrichment (mixture read lean of target between ~120 and 160°F) and afterstart enrichment
  - [ ] Hot-restart behaviour
- [ ] **VE table.** Free-rev cells roughed in (1500–2300 rpm, 30–50 kPa). Next: finish the free-rev corrections, then gentle **off-boost** driving at light throttle and cruise, corrected from logs
- [ ] **Safety sensors and protections.** Oil pressure and second coolant temp into the ECU, with timing pull or boost cut on low oil pressure or high coolant temp
- [ ] **Boost leak test** before adding boost. Pressurize the intake through the turbo inlet with shop air to about 15–20 psi (a PVC cap with a tire valve works)
- [ ] **Before first boost:** review the spark table's boost rows, lower the overboost cut to ~170 kPa, deal with the VICS butterflies
- [ ] **First boost on spring pressure.** Log peak MAP; MAP minus about 101 kPa gives the true spring pressure. Log injector duty
- [ ] **Boost solenoid.** Closed-loop boost control, only after low-end fuel and spark are stable. Not needed for the current goal

## Guard rails

- No boost until the base tune, fuel pressure and safety checks above are done.
- Tune fuel only when fully warm.
- Injector duty decides how much boost is safe on the current injectors.
- Timing stays conservative, most of all around peak torque.
