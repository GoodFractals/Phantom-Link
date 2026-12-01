# Ticket 17 follow-up — 6 ft re-run (2026-11-30)

## Original result (preserved)

Ticket 17's committed table recorded 6 ft as a hard failure: both boards
LINK DOWN from the first sample of an 8-minute window, in the booth with the
antenna mid-breadboard, channel 3, USB tethered. That data stands — it was a
real observation under those conditions.

## Re-run

Log: `logs/sfo17/sfo17_link_D3-retry-6ft_20261130_193859.log` (gitignored).

| Metric | Value |
|---|---|
| Distance | 6 ft, same nominal setup |
| Duration | 8 minutes, 8 samples at 60 s |
| Link | UP on both boards at every sample |
| Session | `0x4e6d6421` throughout — no churn |
| LINK events | 0 (no LINK LOST, no reconnects, no AP re-enable) |
| STA SFO | `33/68 → 45/147` = +12/+79 = **15.2%** |
| AP SFO | `42/50 → 78/86` = +36/+36 = **100%** |
| Reorder | 0 throughout |

## What changed

The original failure and this success are at the same nominal distance but
different moments/setups. Possible causes: antenna orientation, people or
metal between boards, RF activity at the time, or run-to-run variance at the
edge of the link budget. We did not isolate a single variable, so we do not
claim one.

## Honest conclusion

Range in this studio is **conditional, not a fixed specification**. At 6 ft we
have both a controlled failure and a controlled 8-minute success. The only
defensible statement is that the link works somewhere in the 4–7 ft range
depending on conditions, with failures observed at 6 ft in one configuration.

The demo distance should be chosen conservatively (2–4 ft) where the link is
reliably up, not at the edge of a variable boundary.

## Caveat

The log's setup line says "channel 3" from the script template, but the AP was
pinned to channel 11 in the current firmware. The channel field in that line is
a stale template string, not a measurement — do not quote it as evidence.
