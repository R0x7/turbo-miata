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
- [x] **Regulator hose-pull check, before the first drive** (added 2026-12-18; no gauge needed). **Run 2026-12-20: passes.** Fuel per millisecond up roughly 10% with the hose off, and the hose was dry. At warm idle, pull the vacuum hose off the fuel pressure regulator and plug the hose end. The wideband should go about 10% richer straight away (roughly 14.5 → 13.2) and come back when the hose goes on again. No change means the regulator is not seeing vacuum: fix that before logging. Look at and smell the hose end: fuel there means a torn regulator diaphragm, and no drive
- [ ] **Idle and drivability**
  - [x] Idle hunt fixed (timing correction curve)
  - [x] Idle fuel. It read 14.0–14.2 warm on 2026-12-13, but 14.9 (cool intake) to 15.3–15.5 (heat-soaked) on 2026-12-20, against a 14.5 target, with a hunt of about ±50 rpm. Step 12 burned 2026-12-20: 14.2 against a 14.2 target, a steadier mixture and no dip after a rev; the rpm hunt is only a little smaller
  - [x] Idle screw set: 950 rpm at about 30% idle valve duty (2026-12-15)
  - [ ] Injector dead times checked on the car before the driving logs, two ways (no reliable published purple-top data; see [open-issues.md](open-issues.md)): idle AFR before and after the voltage-drop fix (done 2026-12-18: 14.75 → 14.5 for +0.84 V, roughly right), and a five-step mixture sweep at idle with a line fit (widened from a single AFR-target step on 2026-12-18). Swept twice on 2026-12-18, the second time with the idle valve pinned: the intercept came out at about 0.1 ms, which is not a real dead time, so the curve is unchanged. Repeated on fresh oil on 2026-12-20: about 0.25 ms, still not a dead time, so the oil was not the main cause. Left unresolved for the driving logs, where the pulses are longer; it no longer holds up the first drive (see [open-issues.md](open-issues.md))
  - [x] Idle hang after a rev: step 11 loaded and tested 2026-12-20 (under 1,100 rpm about 2 s after a blip, was about 5 s). On a warming engine (2026-12-28) it is fine at 153°F (1.9 s) and a little slow at 140°F (4.4 s). Below about 115°F is still unchecked, because the cold start was not logged. Cold start logged 2026-12-29: 5–6 s to settle after a blip at 100, 121 and 141°F, so the cold rows of the landing table are too high; to be redone with the idle screw
  - [ ] Warm-up enrichment (mixture read lean of target between ~120 and 160°F) and afterstart enrichment
  - [x] Hot restart without throttle (Cranking RPM 700 → 400, 2026-12-15)
- [x] **Oil and filter change before driving** (slight fuel smell in the oil, 2026-12-18; most likely from an earlier flood). Done 2026-12-20
- [ ] **Fix the voltage drop in the switched engine feed** (found 2026-12-15; fixed 2026-12-18 by replacing a cracked 80 A MAIN fuse and a corroded INJ fuse, 0.2–0.3 V left at idle; **back at about 0.8 V on 2026-12-29,** with a new main relay making no difference and the MAIN fuse reading clean; see [open-issues.md](open-issues.md)). To be fixed before any boost on purpose
- [x] **Step 10 before the first drive** (burned 2026-12-18). Overboost protection to fuel cut only and the AFR-safety spark-kill time to 0 s, because the car has a catalytic converter (see [open-issues.md](open-issues.md))
- [x] **VE table, off boost.** Free-rev cells are within a few percent of target from idle to 3,000 rpm (2026-12-15). Gentle **off-boost** driving at light throttle and cruise, corrected from logs. The overboost cut sits at 115 kPa as a guard while this is done. **Done for now 2026-12-28** (steps 13–16)
  - [x] First drive, 2026-12-20: within about 5% of target in the cells reached (idle, and 20–45 kPa around 1,500–2,900 rpm). Step 13 corrects 16 cells
  - [x] More drives for the cells not reached yet: 50–90 kPa, and 3,000–3,500 rpm. Four on 2026-12-28, with steps 14, 15 and 16 written from them. On the drive home steady running averaged 1.0% lean: within 1.5% at 65–85 kPa from 2,000 to 3,600 rpm and within 4% at 42–55 kPa
  - [ ] Still thin, to pick up as the driving goes on: heavy load under 2,000 rpm, and anything above 3,600 rpm
  - [ ] Intake-temperature correction at low air flow (added 2026-12-28). With the intake sensor heat-soaked to 112–125°F the idle and the low-flow cells read 2–10% lean, where they were within 2–4% at 80–100°F. Not corrected in the VE table on purpose
- [ ] **Drivability pass, before any boost** (added 2026-12-18). Each from logs, in this order:
  - [ ] Accel enrichment: TPS-based, threshold set just above what a steady throttle produces, then the added pulse tuned from tip-ins (lean first means more, rich first means less). After the VE table, because it is added on top of it
  - [ ] Overrun fuel cut: no bucking on lift-off, clean pick-up. On the first drive coasting read 11.0–11.9 with the cut flickering on and off. The coasting cells were leaned in steps 13 and 14. With Close Delay at 0 (step 17) manifold pressure on the overrun rose to 20–28 kPa and the cut almost stopped (2026-12-29). Step 18 raised the overrun threshold to 30 kPa and the cut works on every lift-off again. Still to do: how it feels on lift-off and when the fuel returns at about 1,300 rpm, and step 19 (cut delay 1.0 s) for the neutral-blip undershoot that came with it
  - [x] Idle valve off idle (added 2026-12-20). Close Delay 3 → 0 s (step 17) stopped the valve shutting when the throttle opens, but coasting then counted as idling and the idle control shut the valve itself. With the overrun threshold at 30 kPa (step 18, 2026-12-29) clutch-in stops bottom out at 801–965 rpm and road pull-aways at 895–1,091. Parking-speed clutch slipping can still pull it to 350–700 rpm
  - [ ] Idle screw and landing table (added 2026-12-29). With no electrical load the warm idle sits 15–45 rpm high with the valve shut, and after a cold start up to 140 rpm high. Turn the screw in until the no-load warm idle needs about 35–40% valve, then rewrite the landing table: warm rows up to match, cold rows down
  - [ ] Warm-up and afterstart enrichment, from one cold-start log per session
  - [ ] Closed-loop EGO back on, last, with small authority below 90 kPa and none in boost
- [ ] **Safety sensors and protections.** Oil pressure and second coolant temp into the ECU, with timing pull or boost cut on low oil pressure or high coolant temp
- [ ] **Fuel pressure with a gauge. Optional since 2026-12-29; no longer a gate before boost** (it was one from 2026-12-18). The hose-pull check on 2026-12-20 already showed the regulator follows manifold pressure, a static test at idle cannot show the pump falling behind under load, and the wideband, the lean-safety cut and the staged approach to boost cover what is left. What only a gauge still tells: the real base pressure (the injector limit assumes about 43.5 psi, and the key-on prime read about 40) and a leak-down reading, which would point to a weeping injector in the dead-time question. Do the idle reading and the leak-down when a loaner gauge is to hand; the 7 psi step is dropped. The original test, kept for the record: Not verified at idle. Refit a gauge that seals, or use a rail test port: idle with the regulator vacuum line on (expect ~8–10 psi below base), then off and plugged (should return to base, about 43.5 psi). Then, engine off and pump running, put 7 psi into the regulator port with a hand pump: fuel pressure should rise about 7 psi. The 5,500 rpm limit and the injector duty forecast assume the regulator follows boost. The first drives go ahead without it: key-on prime read ~40 psi (2026-12-11), the idle tuned normally and those drives stay under 90 kPa. The fuel table absorbs whatever the pressure is doing, so if this check finds a fault the low-load cells are logged again after the fix
- [ ] **Boost leak test** before adding boost. Pressurize the intake through the turbo inlet with shop air to about 15–20 psi (a PVC cap with a tire valve works)
- [ ] **Before first boost:** deal with the VICS butterflies, then a first-boost tune (plan of 2026-12-17):
  - [x] Spark table's boost rows reviewed: 17° at 150 kPa from 3,488 rpm up, base-map values
  - [ ] Boost timing 4° lower at and below about 4,400 rpm and 3° lower above (about 11–13° through spool and peak torque, 14° at the top). It stays there: 91 octane, no knock sensing
  - [ ] AFR target 11.8 at 150 kPa (12.2 at 125)
  - [ ] Boost rows of the VE table up 10% as a deliberately rich start, and re-spaced to sit where the engine runs (for example 100 / 120 / 140 / 165 kPa instead of 100 / 110 / 150 / 200)
  - [ ] Rev limit 5,500 rpm, on the fixed limit and on the warm end of the coolant curve
  - [ ] Intake-temp timing retard of 1° per 10°F above 120°F (it starts at 180°F now)
  - [ ] AFR safety tightened to 0.7 AFR for 0.5 s at 150 kPa and above
  - [ ] Overboost cut to 135 kPa to start (it is at 115 kPa for no-boost driving), then raised in stages as below
- [ ] **First boost on spring pressure, approached in stages** (changed 2026-12-18). A fixed spring cannot be turned down, so the throttle and the overboost cut do it. Somewhere legal and empty, or on a dyno. The first-boost tune above goes in before the first stage
  - [ ] **Part-throttle boost, cut at 135 kPa.** Third or fourth gear, 2,500–4,000 rpm, hold 105–130 kPa for 3–5 s at a time. Log, correct fuel, repeat. This measures the trend into boost before any full-throttle pull
  - [ ] **Full-throttle pulls, cut at 155 kPa, then 170.** Third gear from 2,500 rpm, full throttle to 4,000 rpm, lift, and read the log before the next pull. Then 4,500, 5,000 and 5,500 rpm, one step per log, correcting fuel in between. Stop extending at 85% injector duty. Abort if the gauge shows leaner than 12.5 in boost. Log peak MAP; MAP minus about 101 kPa gives the true spring pressure, and the log shows whether boost holds flat or creeps up with revs. If the cut trips at 155 kPa, the spring is holding about 8 psi or boost is spiking: read the log, then go to 170
  - [ ] **One fourth-gear pull** over the same range, once third gear is clean to 5,500 rpm. More load and heat; boost often runs slightly higher in a taller gear
- [ ] **Boost solenoid.** Closed-loop boost control, only after low-end fuel and spark are stable. Not needed for the current goal

## Guard rails

- No boost until the base tune, the boost leak test, the first-boost tune and the safety checks above are done. The fuel pressure gauge check is no longer one of them (2026-12-29). The voltage drop in the engine feed is one of them again (2026-12-29): that feed runs the fuel pump and the injectors.
- First drives: after the regulator hose-pull check, light throttle, under about 3,500 rpm and under about 90 kPa MAP, with a log running. The spark table has never been tested under load.
- Tune fuel only when fully warm.
- Injector duty decides how much boost is safe on the current injectors. The forecast is 85% duty at about 5,000–5,500 rpm at 7 psi, so 5,500 rpm is the limit for the boost phase (see [build.md](build.md)).
- Timing stays conservative, most of all around peak torque. With 91 octane and no knock sensor, none is added back without a load-bearing dyno. Whether to add knock sensing will be revisited later (2026-12-18).
- AFR safety is on. Above 55 kPa and 2,500 rpm, a mixture more than about 1.1–1.2 AFR leaner than target for a full second stops the engine as if the key were turned off. Lift off completely and let revs fall below 3,000; it comes back. Save the log.
- The 115 kPa overboost guard cuts in if the turbo makes boost during no-boost driving. It did, three times, on 2026-12-28.
- **Boost arrives early.** At 2,500–3,000 rpm the turbo passes 100 kPa on 18–30% throttle (2026-12-28). Off-boost driving means watching the MAP gauge, not only the pedal: lift at 95 kPa.
