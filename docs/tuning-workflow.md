# Tuning workflow

## How tune changes are made

1. Record a datalog in TunerStudio.
2. The log and the current tune are read (with Claude's help), and each change is written as a **new** dated `.msq` file with a list of exactly what changed.
3. Load it in TunerStudio (File → Open Tune), burn it, run the engine and record another log.
4. Save the `.msq` into [../tunes/](../tunes/) and add a row to its table.

Rules:

- **Never overwrite `CurrentTune.msq`.** TunerStudio rewrites it itself from whatever is in the ECU.
- Always diff a new tune against the one it was built from before loading it.
- One change per file where possible, so a bad result points at one cause.
- Adjustments that need eyes on the engine (timing light, idle screw) are made live in TunerStudio.
- If TunerStudio reports a tune mismatch on reconnect, keep the controller's settings, then confirm the tune still shows "Use Table" and Trigger Angle -19.

## Reading the logs

- **TunerStudio's AFR tops out at 18.0** (the limit of the AEM's analog output). A flat 18.0 means "18 or leaner".
- **Wideband delay at idle is roughly 0.3–0.5 s** (the sensor is in the downpipe after the turbo). Line AFR up against RPM/MAP with that lag.
- **For the first ~12 s after key-on the AFR reads ~7.6** while the sensor heats. Ignore it.
- **Tune fuel only when fully warm.** Warm-up enrichment ends at about 172°F, and the mixture drifts richer as the engine warms even beyond what the enrichment accounts for.
- **At warm idle on table timing the ECU commands about 14°,** so a timing light shows ~14°, not 10°.
- **Cranking voltage is only 8.2–8.9 V at the ECU.**
- Watch for lost-sync events. One appeared in a short log on 2026-12-13.

## A good fuel-tuning log

Fully warm, then: idle 30 s, steady holds at 1,500 / 2,000 / 2,500 / 3,000 rpm, back to idle.

## A hot-restart log

Engine fully warm (180°F+), shut off, wait 2–3 minutes, start a log, restart **without touching the throttle**. Repeat once.

## File formats

**`.msq` (tune)** is XML in ISO-8859-1 with CRLF line endings. Option strings must match exactly (`"Use Table"`, `"Fixed timing"`). VE table rows are MAP (15…200 kPa, low first), columns RPM (500, 700, 1200, 1500, 1800, 2300, 2900…). The repo's `.gitattributes` keeps git from changing the line endings.

**`.mlg` (datalog)** is binary MLVLG v2: a 24-byte header (record length at byte 20, field count at 22), 89-byte field definitions (bit-field types are 0x10–0x12), then data blocks of 4 header bytes + record + 1 checksum byte.
