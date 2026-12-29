# Datalogs

TunerStudio datalogs (`.mlg`) worth keeping: the ones a tune change was based on, and the ones that show a fault.

Not every log needs to be here. Keep the log that explains a change, name the tune that was in the ECU when it was recorded, and say what it shows.

| Log | Tune in the ECU | What it shows |
|---|---|---|
| `2026-12-28_16.06.21.mlg` | `step16` | **Drive home,** 4.7 minutes of running, then key off. The ECU had restarted just before, so this proves step 16 was burned. No boost (84 kPa at most), up to 3,883 rpm. Steady running averages 1.0% lean; 65–85 kPa from 2,000 to 3,600 rpm is within 1.5%. Three near-stalls to 531–547 rpm, two pulling away and one coming to a stop with the idle valve fully closed |
| `2026-12-28_15.54.09.mlg` | `step16` | **Fifth drive,** 5.5 minutes, kept under 102 kPa. Heavy load at 2,050–3,600 rpm now 1–3% lean. Intake heat-soaked to 116–125°F, with the idle and the low-flow cells reading 2–10% lean because of it. The clearest pull-away dip is at 85.8 s: the idle valve goes from 31% to 12% as the revs fall to 504 |
| `2026-12-28_15.44.47.mlg` | `step15` | **Fourth drive, and the first boost on this ECU (not planned).** 10.8 s above 100 kPa in eight excursions, peaks of 101–122 kPa, one at full throttle. The 115 kPa overboost guard cuts fuel at 68.1, 70.3 and 263.4 s. AFR in boost 12.5–13.4, spark 17.4–23.6°. A near-stall to 481 rpm at 149.5 s. Step 16 was built from it |
| `2026-12-28_15.32.02.mlg` | `step14` | **Third drive,** 8.6 minutes, starting with a hot start, which proves step 14 was burned. Up to 3,935 rpm and 87 kPa. The light-load lean spot at 2,900 rpm is gone (1.5%, was 9%); 2,450–3,300 rpm at 42–65 kPa is still 3–7% lean. Step 15 was built from it |
| `2026-12-28_15.08.20.mlg` | `step13` | **Second drive,** 17 minutes: a warm-up idle from 115°F with blips at 140 and 153°F, then 12 minutes of driving. Up to 3,448 rpm and 98 kPa, no stall, no cuts. Lean by 7–9% around 2,900 rpm at 32–52 kPa (one 6 s stretch at 16.3), rich by 9–13% coasting. Step 14 was built from it |
| `firstdrive.mlg` | `step12` | **First drive on the new ECU,** 2026-12-20. 7.6 minutes, fully warm (192–203°F, fan on), up to 2,972 rpm, 14.8% throttle and about 81 kPa. One stall pulling away at 96.7 s with about 2% throttle; the wideband reads 7.3–7.9 for about 25 s after the restart, so 96–126 s is left out of the fuel numbers. Steady cruise is within about 5% of target nearly everywhere it reached. Step 13 was built from it |
| `2026-12-20_16.25.53.mlg` | `step12` | **Step 12 test.** Warm-up from 111°F, then three blips at 180°F. Warm idle 14.17–14.26 against the 14.2 target. After a blip the idle valve lands at 32.9%, the engine is under 1,100 rpm in 1.5–2.0 s and the dip is gone (lowest 940–975 rpm) |
| `2026-12-20_13.42.08.mlg` | `step11` | **Step 11 test.** Five blips to 3,800–4,300 rpm at 190–201°F. The idle valve lands at 34.5% and the engine is under 1,100 rpm in 1.9–2.1 s, with a dip to 729–862 rpm about 2.4 s after the throttle closes |
| `2026-12-20_13.37.30.mlg` | `step10` | **Regulator hose-pull check,** after a hot restart (intake 97°F, fan on, 13.2 V). Hose on: AFR 15.5, MAP 33.0 kPa, pulse width 2.72 ms. Hose off and plugged, about 24–45 s: 14.4, 31.4 kPa, 2.54 ms. Hose back on: 15.3 |
| `2026-12-20_13.26.19.mlg` | `step10`, then the pinned sweep tunes, then `step10` | **Pinned dead-time sweep on fresh oil.** Targets 13.0, 10.5, 15.5, then 13.0 again. Intercept 0.23–0.28 ms |
| `smallIdlehunt.mlg` | `step10` | **The small idle hunt,** recorded 2026-12-20 before the sweep. 181°F, 950 rpm swinging 872–1,015 on a 2 s cycle, AFR mean 14.86 |
| `2026-12-18_21.10.12.mlg` | `step10`, then the pinned sweep tunes, then `step10` | **Second dead-time sweep, idle valve pinned at 28.2%.** Targets 14.5, 13.0, 11.5, 10.5, 15.5, 14.5. Intercept about 0.1 ms |
| `2026-12-18_20.56.56.mlg` | `step10`, then the sweep tunes, then `step10` | **First dead-time sweep, closed-loop idle on.** Targets 14.5, 13.5, 12.5, 11.5, 15.5. The mixture moves about two-thirds as far as commanded |
| `2026-12-18_20.45.30.mlg` | `step9`, then `step10` burned | **The idle hang.** Five throttle blips at 568–605 s: the idle valve lands at 43.9% and the idle sits at 1,350–1,550 rpm for 6–8 s |
| `2026-12-18_20.24.21.mlg` | `step9` | **After the voltage-drop fix (new fuses).** Hot start at ~180°F, partway into the key-on prime: 11.4–11.5 V while the pump primes, 11.8 V after (the pump cost about 1.1 V before). Cranking 8.9–9.0 V. Warm idle at 950 rpm, 13.7 V, AFR 14.4–14.7, pulse width 2.70 ms |
| `2026-12-15_20.50.37.mlg` | `step8`, then `step9` burned afterwards | Third clean hot start, five minutes of idle at 950 rpm (AFR 14.1–14.5), coolant peaking at about 201°F and coming back down |
| `2026-12-15_20.45.32.mlg` | `step8` (Cranking RPM 400) | Two no-throttle hot starts at 181–184°F, both clean. The dip to 704–760 rpm after firing is still there but harmless |
| `2026-12-15_20.40.19.mlg` | `step7` (Cranking RPM 700) | **The hot-restart stall.** At 189°F the engine fires to 735 rpm, dips to 698, drops back into cranking mode (timing 14° → 10°, pulse width ~10 → 18 ms) and dies. A second try with throttle starts |
| `2026-12-15_20.35.54.mlg` | `step7` | Fuel-tuning log: idle, then steady holds at ~1,500 / 1,900 / 2,500 / 3,000 rpm. The wideband cross-check was done on the 1,900 hold |
| `2026-12-15_20.27.22.mlg` | `step7` | Cold start at 66°F and warm-up. Idle valve pinned at 10.2% with idle at 1,100+ rpm, then the idle air screw is turned in near the end |
| `2026-12-13_13.50.40.mlg` | Fixed timing 10° (timing check) | Hot start at 178°F: caught at ~700 rpm, sagged to ~370, only just recovered |
| `2026-12-13_13.58.23.mlg` | Fixed timing 10° (timing check) | Hot start at ~190°F: caught and died twice, started on the third try with a quarter throttle |

How to read them: [../docs/tuning-workflow.md](../docs/tuning-workflow.md).
