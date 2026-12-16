# Open issues and things to verify

## Open faults

### Alternator not charging

Since 2026-12-13. Charge light on, belt tight. ECU voltage with the engine running was 12.5–13.5 V with a battery charger connected (12.5–12.7 V even at 2,900 rpm). The main fuse is fine (the car runs on battery power).

To diagnose:

1. Check the plug on the back of the alternator and the heavy B+ cable on its stud.
2. Check the main/alternator fuses.
3. Measure voltage at the battery with the charger disconnected.
4. Measure voltage at the alternator's output stud, engine off and running.
5. Bench test or replace.

The car can't be driven until this is fixed. Keep the charger on the battery for tuning sessions.

### Hot-start problem (cause not confirmed)

What happened on 2026-12-13:

- At about 190°F coolant the engine would not restart. On two tries it caught, reached 700–800 rpm, then dropped to zero within about a quarter second.
- It started on the next try with about a quarter throttle and held near 1,500 rpm for a few seconds.
- The hot start before that (178°F) showed the same thing in milder form: caught at ~700 rpm, sagged to ~370, only just recovered.
- Hot starts on table timing earlier in the day (174–176°F) worked, with a small dip. The cold start (78°F) had no dip.

Conditions at the time:

- Both bad starts were on fixed timing 10° during the timing check, when real timing was only about 6–8° BTDC. Timing is now correct, and **no hot restart has been logged since**, so it isn't known whether the problem remains.
- Cranking voltage was 8.2–8.6 V at the ECU.
- Right after the engine catches, RPM dips back under the cranking threshold and the pulse width jumps from ~9 ms to ~17 ms (the ECU drops back into cranking fuel). On a hot engine that may be flooding it. A suspicion from the logs, not confirmed.

What to do:

1. Log a hot restart on the current tune (see [tuning-workflow.md](tuning-workflow.md)).
2. If it starts cleanly, the cause was the low timing during the check. Close this.
3. If it still sags or dies, look at the hot end of the cranking pulse and after-start enrichment, the cranking RPM threshold, the idle valve's cranking duty, and cranking voltage.
4. Until it's sorted: a quarter throttle while cranking gets it going. If it only sputters, floor the pedal and crank 5 seconds to clear it, then try again with a quarter throttle.

### Fuel readings to correct

Last readings (2026-12-13), all pending the wideband cross-check:

| Where | AFR | |
|---|---|---|
| ~1,350 rpm / 36 kPa | 15.4–15.6 | Lean |
| ~2,000 rpm | 13.5–14.7 | About right to slightly rich |
| ~2,900 rpm / 41 kPa | 16.4–16.6 | Lean |
| 700–1200 rpm × 45–50 kPa | | Raised early in the session against a lean reading that was probably one row lower. Likely too rich |

### Idle valve

On table timing the idle valve sat at its closed floor (10.2% duty) with idle 50–80 rpm over the 950 target. Real timing is now ~4° more advanced than during those runs. Recheck at warm idle; if duty is pinned at 10.2%, turn the idle air screw in a little.

### Cooling at a long idle

Fan runs and the dash gauge sits in its usual spot. Coolant held 173–183°F at first, then climbed to 202°F during a long stationary idle. Check the fan-on temperature in the tune.

## To verify

- [ ] Why the alternator isn't charging
- [ ] TunerStudio AFR vs AEM gauge at a steady 2,000 rpm (and whether the fan was running)
- [ ] Hot restart on correct timing
- [ ] Timing rechecked at ~3,000 rpm with Trigger Angle -19
- [ ] Idle valve duty at warm idle with corrected timing; idle screw if needed
- [ ] Are the 700–1200 rpm × 45–50 kPa VE cells too rich?
- [ ] Injector dead times match published purple-top data
- [ ] Fuel pressure at idle, vacuum line on vs off
- [ ] Fuel pressure regulator type: is it boost-referenced 1:1?
- [ ] Return line size (measure before buying fittings)
- [ ] Fan-on temperature in the tune; how high coolant gets at a long idle
- [ ] Actual wastegate spring pressure (from the first boosted datalog)
- [ ] Static compression ratio and exact ring gaps (the machine shop may have the figures)
- [ ] Which timing belt is fitted: the Gates TCK179 kit belt (Feb 2025) or the Gates T179RB (April 2026)?
- [ ] Some parts were listed by the vendor for a 1.6 car (valve cover gasket and seals, clutch master and slave). Confirm they went on this car
- [ ] VICS butterflies: resting position; delete or secure before boost

## Resolved

- [x] **No RPM while cranking, empty tooth logger (2026-11-13)** → weak battery sagging under cranking. Fixed by fully charging it.
- [x] **Synced but wouldn't start** → ignition timing. The engine was firing about 26° retarded (about 16° ATDC at a commanded 10° BTDC) because of the 1.6 CAS clocking on the NB head. Trigger Angle 10 → -15 got it started; -19 is the final value.
- [x] **Idle hunt (~820–1,350 rpm every ~2 s)** → the idle RPM timing correction curve was backwards. Mirrored.
- [x] Ignition timing verified with a timing light; CAS paint-marked
- [x] TunerStudio AFR matches the AEM gauge at idle
- [x] IAT reads ambient
- [x] Fuel algorithm is Speed Density; trigger and spark settings match NA CAS / wasted spark
