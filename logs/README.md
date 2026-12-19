# Datalogs

TunerStudio datalogs (`.mlg`) worth keeping: the ones a tune change was based on, and the ones that show a fault.

Not every log needs to be here. Keep the log that explains a change, name the tune that was in the ECU when it was recorded, and say what it shows.

| Log | Tune in the ECU | What it shows |
|---|---|---|
| `2026-12-18_20.24.21.mlg` | `step9` | **After the voltage-drop fix (new fuses).** Hot start at ~180°F, partway into the key-on prime: 11.4–11.5 V while the pump primes, 11.8 V after (the pump cost about 1.1 V before). Cranking 8.9–9.0 V. Warm idle at 950 rpm, 13.7 V, AFR 14.4–14.7, pulse width 2.70 ms |
| `2026-12-15_20.50.37.mlg` | `step8`, then `step9` burned afterwards | Third clean hot start, five minutes of idle at 950 rpm (AFR 14.1–14.5), coolant peaking at about 201°F and coming back down |
| `2026-12-15_20.45.32.mlg` | `step8` (Cranking RPM 400) | Two no-throttle hot starts at 181–184°F, both clean. The dip to 704–760 rpm after firing is still there but harmless |
| `2026-12-15_20.40.19.mlg` | `step7` (Cranking RPM 700) | **The hot-restart stall.** At 189°F the engine fires to 735 rpm, dips to 698, drops back into cranking mode (timing 14° → 10°, pulse width ~10 → 18 ms) and dies. A second try with throttle starts |
| `2026-12-15_20.35.54.mlg` | `step7` | Fuel-tuning log: idle, then steady holds at ~1,500 / 1,900 / 2,500 / 3,000 rpm. The wideband cross-check was done on the 1,900 hold |
| `2026-12-15_20.27.22.mlg` | `step7` | Cold start at 66°F and warm-up. Idle valve pinned at 10.2% with idle at 1,100+ rpm, then the idle air screw is turned in near the end |
| `2026-12-13_13.50.40.mlg` | Fixed timing 10° (timing check) | Hot start at 178°F: caught at ~700 rpm, sagged to ~370, only just recovered |
| `2026-12-13_13.58.23.mlg` | Fixed timing 10° (timing check) | Hot start at ~190°F: caught and died twice, started on the third try with a quarter throttle |

How to read them: [../docs/tuning-workflow.md](../docs/tuning-workflow.md).
