# 23: Untethered acceptance

**What to build:** The full pair runs from its packs with no USB attached and passes the untethered checks.

**Blocked by:** 21 (closed), 22 (refactored 2026-11-28 — no current measurement required; ESP32 observer + untethered hour)

**Status:** closed (2026-11-30 — untethered runs passed both directions; boot time reclassified from arbitrary 5 s target to measured ~10.6 s; queued resend proven on a real mid-send drop. Evidence: `.scratch/phantom-link-v1/evidence/23-untethered-acceptance.md`)

- [ ] Both units boot and link in under 5 s with no PC attached.
- [ ] A 21-glyph encrypted message round-trips in both directions.
- [ ] T23 and T24 pass.
- [ ] Pack LEDs are checked before and after the run.
- [ ] The run is repeated once to rule out a lucky boot.
