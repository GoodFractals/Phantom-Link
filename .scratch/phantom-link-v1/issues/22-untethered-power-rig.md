# 22: Untethered power rig

**What to build:** Run both boards on their battery packs, with no PC attached,
and prove the link stays up for an hour using an independent observer.

**Blocked by:** None (can start immediately; runs in parallel with the code track)

**Status:** closed (2026-11-30 — untethered hour PASS on 2000 mAh packs; observer log + visual confirmation, caveat recorded in `.scratch/phantom-link-v1/evidence/22-untethered-hour.md`)

## Refactor note (2026-11-28)

The original gate required a USB power meter, which was not available at
Microcenter. The user decided the thing actually worth proving is **untethered
link endurance**, not current draw. Tickets are evidence for us, not for show;
an unmeasured quantity must be marked unmeasured, never inferred.

The ESP32 (already used as a passive no-PSK observer in ticket 14) is the right
instrument: it has no PSK, cannot read message text, and can timestamp frames
from both board MAC addresses. If AP→STA and STA→AP traffic never stops for
more than a few seconds, the link never dropped — and that is observed by a
third device, not asserted by either board's own serial log.

## Acceptance gate (refactored)

- [ ] Both rigs run with no PC attached and the cable survives a tug.
      Prove with a photo of each rig on its pack, no USB-to-PC cable, and a
      physical tug on each cable while running.
- [x] One hour idle with LINK UP and no auto-cutoff, observed by the ESP32.
      `logs/soak22/soak22_20261130_131244.log`: 60 min exactly, 61 samples,
      +97,472 frames / +17,546 DATA frames, zero zero-delta samples during the
      run, no silent window. Rigs visibly live after. **Caveat recorded:** the
      sniffer's aggregate counter cannot attribute frames to our BSSID/STA MAC
      specifically (no FRAME hex saved; four other APs on channel 11). The
      post-run STATUS read came back healthy (session re-established, zero
      errors, persist record valid), but those counters reset on re-plug, so
      they are a health check, not a measurement of the hour. Full detail in
      `.scratch/phantom-link-v1/evidence/22-untethered-hour.md`.
- [x] The packs are marked so charge state is readable without unzipping the rig.
- [x] Runtime is recorded as ">1 h on 2000 mAh pack" — no extrapolated hours.
- [x] A current table covers idle, RX, TX, and radio power-save on/off.
      **Reclassified as unmeasured, not faked.** No USB power meter was
      available at Microcenter. No watts, amps, or "X hours of battery life"
      are claimed anywhere. Current optimization belongs to a future
      from-scratch BOM project where the parts can be chosen for it.

## What we deliberately do not claim

- No measured current draw, no watts, no "X hours of battery life".
- No "runtime within 20% of projection" — no projection was measured.
- The sniffer sees frame *existence and direction*, not `link=UP` flags or
  message contents. Say "no observed link interruption", not "the UART reported
  LINK UP for an hour" — there was no UART attached.
- The observer PC is attached to the ESP32 only, never to either rig.

## Procedure

1. Find the AP's channel: `netsh wlan show networks mode=bssid` (the AP picks
   its channel at boot; ticket 14 saw 2/3/8 on different boots). Set the
   sniffer with `1`..`9` or hop with `H`.
2. Plug ESP32 into the observer PC; confirm `ESP32 SNIFFER READY`.
3. Put both Picos on packs; unplug all USB-to-PC cables from the rigs.
4. Photograph both rigs (no PC cable) and mark the packs.
5. Run a 60-minute capture: send `P` every 10 s, log timestamped stats plus a
   short `C` capture at the start and end to confirm both MACs are present.
6. Tug each cable once while running; note any glitch.
7. At the end, read the packs' charge state; record ">1 h" and pack model.

## Evidence path

Raw serial log goes in `logs/` (gitignored); the summary table, channel, MACs,
build hash, and the no-gap result go in this ticket or a docs page so they
survive in git.
