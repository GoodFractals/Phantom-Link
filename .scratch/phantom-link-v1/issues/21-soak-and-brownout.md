# 21: 24 h soak and brownout recovery

**What to build:** A day-long run with a message every five minutes, plus deliberate power pulls mid-transmit.

**Blocked by:** 20

**Status:** closed (2026-11-28: 24.24 h soak PASS, zero resets; both boards recovered from a live mid-TX power pull)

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
- [x] Pulling power mid-TX leaves both sides recoverable.
      2026-11-28: both boards unplugged in turn while live with constant radio
      traffic. Peer logged `LINK LOST (timeout)` in ~3 s, restarted board
      re-handshook, fresh ECDH keys derived on both sides, both returned to
      LINK UP on session `0x422d6bd9`. STA delivered 331 frames in the 2 min
      after recovery with zero auth/crypto/wrong errors. Evidence:
      `.scratch/phantom-link-v1/evidence/21-mid-tx-power-pull.md`.
- [x] The persisted counters tell the story after the run.
      `persist seq` advanced 0→1482 with `valid=1` throughout (one record per
      minute); CRC-checked ring survived the full run without a reset.
- [x] Any reset is explained, not dismissed.
      There were no resets. An earlier partial soak was stopped intentionally
      for UI work and is labelled `STOPPED_INTENTIONALLY.md`, not hidden.
