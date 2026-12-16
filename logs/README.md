# Datalogs

TunerStudio datalogs (`.mlg`) worth keeping: the ones a tune change was based on, and the ones that show a fault.

Not every log needs to be here. Keep the log that explains a change, name the tune that was in the ECU when it was recorded, and say what it shows.

| Log | Tune in the ECU | What it shows |
|---|---|---|
| `2026-12-13_13.50.40.mlg` | Fixed timing 10° (timing check) | Hot start at 178°F: caught at ~700 rpm, sagged to ~370, only just recovered |
| `2026-12-13_13.58.23.mlg` | Fixed timing 10° (timing check) | Hot start at ~190°F: caught and died twice, started on the third try with a quarter throttle |

The log files still need copying in from the tuning laptop.

How to read them: [../docs/tuning-workflow.md](../docs/tuning-workflow.md).
