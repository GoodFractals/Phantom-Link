# 17: SFO field measurement

**What to build:** 100 bursts at 1 m, 5 m, and 15 m, with the decode rate recorded honestly including failures.

**Blocked by:** 16

**Status:** ready-for-human

- [ ] Three distances measured with at least 100 bursts each.
      **2026-11-28 revision:** the studio's RF ceiling is much lower than
      expected — 5 ft dropped the link (LED off), 4 ft appeared to be the max.
      Distances are now chosen empirically: **4 ft and 6 ft first** (6 ft tests
      whether the link-recovery fix changed anything), then further if 6 ft
      holds. The antenna sits mid-breadboard with no keep-out; this is recorded
      as a condition, not fixed (the audit rejects modifying the certified
      antenna on primary rigs).
- [ ] A table of attempts, good decodes, and rate is committed to docs.
- [ ] The worst result is reported, not only the best.
- [ ] The demo distance is chosen and recorded.
- [ ] Conditions that affect the rate (orientation, people, channel) are noted.
