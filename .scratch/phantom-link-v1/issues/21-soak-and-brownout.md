# 21: 24 h soak and brownout recovery

**What to build:** A day-long run with a message every five minutes, plus deliberate power pulls mid-transmit.

**Blocked by:** 20

**Status:** partially closed (2026-11-28: 24 h soak PASS with zero resets; power-pull-mid-TX gate still open)

- [x] 24 h with a message every 5 min, zero resets and zero wedged sends.
      `logs/soak21/soak21_20261127_111856.log`: 288/288 cycles, 24.24 h, one
      session `0xa262c908` on both boards, 447k/457k accepted frames, zero
      `LINK DOWN`, zero resets, zero auth/crypto/wrong, `gap <= 19` from
      ordinary radio loss. Full 294-line scan found no anomaly line. Report:
      `soak21_20261127_111856_report.md`. Build HEAD `208f309`.
- [x] Memory and counter values remain bounded.
      Ratchet counters advanced 1→288 exactly in step with cycles; persist
      record rotated through 16 slots and `valid=1` at every sample. No
      counter resets or wrap in 24 h.
- [ ] Pulling power mid-TX leaves both sides recoverable.
      Not yet performed — needs the user to unplug a board at a chosen moment.
      Ticket 18 already proves clean recovery from power cycles at idle;
      this is the mid-transmit variant.
- [x] The persisted counters tell the story after the run.
      `persist seq` advanced 0→1482 with `valid=1` throughout (one record per
      minute); CRC-checked ring survived the full run without a reset.
- [x] Any reset is explained, not dismissed.
      There were no resets. An earlier partial soak was stopped intentionally
      for UI work and is labelled `STOPPED_INTENTIONALLY.md`, not hidden.
