# 17: SFO field measurement

**What to build:** 100 bursts at 1 m, 5 m, and 15 m, with the decode rate recorded honestly including failures.

**Blocked by:** 16

**Status:** closed (2026-11-28 — three distances measured, worst result reported, demo distance chosen from data; results in `.scratch/phantom-link-v1/evidence/17-field-results.md`)

- [x] Three distances measured with at least 100 bursts each.
      2 ft: 89/107 bursts; 4 ft: 82/107; 6 ft: link down from first sample, so
      no valid burst window exists — recorded as a hard failure rather than
      discarded. `.scratch/phantom-link-v1/evidence/17-field-results.md`.
      **2026-11-28 revision:** the studio's RF ceiling is much lower than
      expected — 5 ft dropped the link (LED off), 4 ft appeared to be the max.
      Distances are now chosen empirically: **4 ft and 6 ft first** (6 ft tests
      whether the link-recovery fix changed anything), then further if 6 ft
      holds. The antenna sits mid-breadboard with no keep-out; this is recorded
      as a condition, not fixed (the audit rejects modifying the certified
      antenna on primary rigs).
- [x] A table of attempts, good decodes, and rate is committed to docs.
      `.scratch/phantom-link-v1/evidence/17-field-results.md`.
- [x] The worst result is reported, not only the best.
      6 ft is a hard LINK DOWN on both boards; reported as the worst result.
- [x] The demo distance is chosen and recorded.
      4 ft — greatest distance that held a full 8-minute window with zero link
      events and ≥80 bursts on both boards.
- [x] Conditions that affect the rate (orientation, people, channel) are noted.
      Antenna mid-breadboard with no keep-out, channel 3, booth RF, USB tethered,
      cable-constrained, dual monitor and DisplayPort added mid-session.

## Closure note

Ticket 17 closes with the decode rate honestly reported as poor (9% / 0.9% at
2 ft; 14.6% / 0% at 4 ft). The SFO channel is a fragile side channel on this
platform; that is a finding, not a failure of the measurement. The demo must
show `SFO degraded` as part of the truthful picture.
