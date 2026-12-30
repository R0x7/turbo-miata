# Tuning workflow

## How tune changes are made

1. Connect the tune folder at the start of the session, so the tune in the ECU can be checked first and each log read as soon as it is stopped. Record a datalog in TunerStudio.
2. The log and the current tune are read (with Claude's help), and each change is written as a **new** dated `.msq` file with a list of exactly what changed.
3. Load it in TunerStudio (File → Open Tune), burn it, run the engine and record another log.
4. Save the `.msq` into [../tunes/](../tunes/) and add a row to its table.

Rules:

- **Never overwrite `CurrentTune.msq`.** TunerStudio rewrites it itself from whatever is in the ECU. It does not do so the moment a tune is opened: on 2026-12-20 it lagged a load by a minute or more, so the log is the quicker proof that a tune is active. The file never shows whether Burn was pressed.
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
- **Cranking voltage is only 7.9–8.9 V at the ECU**, and cranking speed is 200–240 rpm. That figure includes the feed loss below, so the battery itself is probably nearer 9.5–10 V while cranking.
- **The ECU reads below the battery,** because the feed it measures really is lower, and it sits about 0.3 V under the diagnostic box +B terminal on top of that. Battery to +B was 1.3–1.7 V on 2026-12-15, 0.2–0.3 V after new fuses on 2026-12-18 (ECU 13.7 V) and about 0.8 V again on 2026-12-29 (ECU 13.3 V with 14.4 V at the battery). An open fault; see [open-issues.md](open-issues.md). Key-on with the engine off it reads 10.5–10.8 V while the fuel pump primes and 11.6–12.0 V once the pump stops.
- **`porteh` bit 16 is the fuel pump output:** on for the two-second prime at key-on, off until cranking, then on while the engine runs.
- Idle AFR drifts from about 14.5 at 170°F to 14.1–14.2 at 184°F and above.
- The fan switches on at 190°F and off at 185°F. In the log, `portp` reads 4 while it runs, and the ECU voltage sits near 13.2 V instead of 13.6–13.7 V.
- **A hot restart idles lean.** On 2026-12-20, two minutes after a hot restart (intake heat-soaked to 97°F, fan on), the idle read 15.3–15.5 where it had read 14.9 with a 76°F intake. The ECU's air-density correction accounts for about 2% of that.
- The "Engine" field is a bit field: 1 = running, 2 = cranking, 4 = afterstart enrichment, 8 = warm-up, 16 = accel enrichment, 32 = decel.
- **The idle valve's closed position is 10.2% duty with the fan off and 11.8% with it on.**
- **Below about 22–25% duty the idle valve does nothing.** In the traces after a blip the revs follow the duty down to about 22% and not at all from there to the 10.2% floor. A valve sitting on the floor with the idle over target means the engine has more air than it needs from elsewhere.
- **"Engine in overrun" and "Engine idling" are the ECU's own state flags.** Closed-loop idle runs only in the idling state. If a coasting engine shows as idling, the idle control will wind the valve shut (2026-12-29).
- **Electrical load shows in the idle.** Switching the headlights off at a warm idle dropped manifold pressure from 33 to 31 kPa and raised the ECU voltage from 13.1 to 13.4 V.
- **Log file names use the laptop's clock,** which runs an hour ahead of local time.
- Watch for lost-sync events. A count that appears at a stall is the stall itself, not a trigger fault.

## A good fuel-tuning log

Fully warm, then: idle 30 s, steady holds at 1,500 / 2,000 / 2,500 / 3,000 rpm, back to idle.

## Correcting the fuel table from a drive

How steps 14 to 16 were made (2026-12-28):

1. **Keep only steady samples.** MAP within 3 kPa, rpm within 150 and throttle within 1.5% over the previous 0.8 s, fully warm, with no accel enrichment, decel or fuel cut in that window. Read the AFR 0.3 s later and compare it with the target at the sample.
2. **Spread each sample over the four cells around it,** with the same weights the ECU uses to interpolate (weighted by each cell's VE), and fit all the cell corrections together. Booking each sample to its nearest cell under-corrects when the driving sits between two columns; that is how the dip at 2,900 rpm survived step 13.
3. **Scale by how much data a cell has:** nothing under 1 s of weight, the full correction at 5 s. Drop anything under 1.5% and cap a single step at 8%.
4. **Leave idle samples out** of the fit. The idle cells are set separately.
5. When the driving is too unsteady for that filter, a looser one (MAP within 6 kPa, rpm within 250, throttle within 4% over 0.6 s) shows the direction. Say so when a change rests on it.

Things that fool it:

- **After an overrun fuel cut the wideband swings for several seconds** (13 to 17.8). Throw out closed-throttle samples that follow a cut.
- **A hot intake leans the low-flow end.** Readings taken with the intake sensor above about 110°F are 2–3% lean at idle and more when coasting. Do not correct the table for them.
- **A rising MAP reads a little lean,** because the target gets richer with load and the wideband lags. Check that samples with MAP flat or falling agree before believing it.

## A hot-restart log

Engine fully warm (180°F+), shut off, wait 2–3 minutes, start a log, restart **without touching the throttle**. Repeat once.

## A dead-time sweep log

Fully warm, closed-loop off, nothing switching on or off (lights, blower), and note whether the radiator fan is running. Step the idle AFR target through 15.5, 14.5, 13.5, 12.5 and 11.5, holding each for 30–40 s. Skip a step if the idle turns rough or misfires. From the log: average pulse width, MAP, measured AFR and voltage for each step, then pulse width plotted against MAP ÷ AFR. The line's intercept is the dead time at that voltage. Put the normal tune back afterwards.

**Pin the idle valve first (learned 2026-12-18).** With closed-loop idle on, the valve moves between steps, MAP shifts, and the intercept then depends on how airflow is assumed to follow MAP. Narrow the closed-loop idle duty limits to one step either side of the normal warm duty for the test. With the valve still and MAP well under half of atmospheric, the idle air flow is choked and constant, so plot pulse width against 1 ÷ (rpm × AFR) instead; idle speed will wander and that is fine. An intercept far below 0.5 ms is not a dead time: look for fuel that does not come from the injectors (fuel in the oil, a leaking regulator diaphragm) before touching the curve. On the lean steps the valve sits at the upper limit (73 steps, not 72), so fit the rich steps alone and then with the lean step added. Repeat the first step at the end: if the two agree, nothing drifted during the run.

## File formats

**`.msq` (tune)** is XML in ISO-8859-1 with CRLF line endings. Option strings must match exactly (`"Use Table"`, `"Fixed timing"`). VE table rows are MAP (15…200 kPa, low first), columns RPM (500, 700, 1200, 1500, 1800, 2300, 2900…). The repo's `.gitattributes` keeps git from changing the line endings.

**`.mlg` (datalog)** is binary MLVLG v2, big-endian: a 24-byte header (data start at byte 16, record length at byte 20, field count at 22), 89-byte field definitions (type, 34-byte name, 10-byte units, display style, float scale, float transform, digits, category; value = (raw + transform) × scale; bit-field types are 0x10–0x12), then data blocks of 4 header bytes + record + 1 checksum byte.
