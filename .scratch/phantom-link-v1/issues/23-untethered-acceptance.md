# 23: Untethered acceptance

**What to build:** The full pair runs from its packs with no USB attached and passes the untethered checks.

**Blocked by:** 21 (closed), 22 (refactored 2026-11-28 — no current measurement required; ESP32 observer + untethered hour)

**Status:** ready-for-human

- [ ] Both units boot and link in under 5 s with no PC attached.
- [ ] A 21-glyph encrypted message round-trips in both directions.
- [ ] T23 and T24 pass.
- [ ] Pack LEDs are checked before and after the run.
- [ ] The run is repeated once to rule out a lucky boot.
