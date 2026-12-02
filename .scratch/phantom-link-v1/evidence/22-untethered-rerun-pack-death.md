# Ticket 22 — untethered re-run stopped by depleted pack (2026-12-01)

## Setup

- Both Picos on 2000 mAh packs, no USB to PC (COM4/COM5 absent).
- ESP32 sniffer on channel 11, stats every 10 s.
- Ports verified OK before the run; both boards `LINK UP`, shared session.
- Log: `logs/soak22/soak22_20261201_130320.log` (gitignored). The earlier
  `soak22_20261201_130011.log` was a false start with no samples.

## Result — INCOMPLETE, not a pass

| Metric | Value |
|---|---|
| Samples | 44 |
| First / last | 13:03:22 / 13:51:35 |
| Elapsed | **48.2 minutes** — short of the 60-minute gate |
| Frames | 11 → 77,182 (+77,171) |
| DATA frames | 2 → 12,554 (+12,552) |
| Zero-delta samples | 1 (the first, no baseline) — zero during the run |

Traffic was continuous through the last sample at 13:51:35 — no gap, no silent
window. The user then observed one battery pack depleted and stopped the run
to charge both packs. The observer was stopped on that instruction.

## Important context — the packs were NOT recharged between runs

The user confirmed the packs were not recharged after the original 2026-11-30
one-hour run. So this re-run continued on the **same charge**. Cumulative
runtime on that charge is approximately:

- 2026-11-30 run: ~60 minutes
- 2026-12-01 re-run: ~48 minutes
- **Total: ~108 minutes on one charge** before output stopped

That is a much better result than "died at 48 min" — the pack powered roughly
1 hour 48 minutes of untethered operation across two sessions. The 48-minute
stop was on an already-used pack, not a fresh-pack failure.

**Cause not established.** Two possibilities: (1) the pack was genuinely
depleted, or (2) it auto-cut off at low load — cheap power banks often shut
their output down below a current threshold, and OLED blanking lowers draw.
The user noted a phone-charge test would distinguish them; it was not run.
Do not claim "depleted" as fact.

## Honest conclusion

This re-run **does not independently pass ticket 22's one-hour gate** because it
was stopped at 48 minutes. The original 2026-11-30 run (60 min, continuous
traffic, zero resets) remains the passing evidence. This run is recorded as a
second data point showing the link held for another 48 minutes on the same
charge, and that output stopped only after roughly 108 minutes total —
depletion vs low-load auto-cutoff not distinguished (see above).

Do not claim "measured runtime" or "X hours of battery life" — no current or
capacity instrumentation exists (ticket 22 reclassified those as unmeasured).
"Over 100 minutes of untethered operation across two runs on one charge" is an
observed fact, not a specification.

## Next

Charge both packs and re-run a clean 60-minute test when ready. Until then the
original evidence stands, with this re-run disclosed alongside it.
