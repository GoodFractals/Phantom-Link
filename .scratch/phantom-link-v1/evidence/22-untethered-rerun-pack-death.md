# Ticket 22 — untethered re-run stopped by pack death (2026-12-01)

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
window. The user then observed one battery pack die and stopped the run to
charge both packs. The observer was stopped on that instruction.

## Honest conclusion

This re-run **does not pass ticket 22's one-hour gate**: it covered 48 minutes
before a pack died. It does show the link held with continuous traffic for the
whole time the rigs were powered. The original 2026-11-30 run (60 min, zero
resets) remains the passing evidence; this run is recorded as a second data
point that ended early for a power reason, not a link reason.

This is also a real finding about the cheap packs: one of them did auto-cut off
under load at around 48 minutes. That is the exact failure mode the ticket's
"no auto-cutoff for one hour" gate was written to catch. Do not claim ">1 hour
on a 2000 mAh pack" from this run.

## Next

Charge both packs and re-run when ready. Until then the honest claim remains
the original 24 h-soak + 60 min-untethered evidence, with this failed re-run
disclosed alongside it.
