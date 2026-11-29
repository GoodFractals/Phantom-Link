# 22: Untethered power rig

**What to build:** Run both boards on their battery packs, with no PC attached,
and prove the link stays up for an hour using an independent observer.

**Blocked by:** None (can start immediately; runs in parallel with the code track)

**Status:** refactored 2026-11-28 — ready-for-human; current-table criterion reclassified as unmeasured (see below)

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
- [ ] One hour idle with LINK UP and no auto-cutoff, observed by the ESP32.
      Sniffer on the AP's channel, logging `P` (stats) every ~10 s for 60 min.
      Analysis: frames from both the AP BSSID and the STA MAC continue with no
      gap > 10 s. Save the timestamped log with the build hash.
- [ ] The packs are marked so charge state is readable without unzipping the rig.
- [ ] Runtime is recorded as ">1 h on 2000 mAh pack" — no extrapolated hours.
- [ ] A current table covers idle, RX, TX, and radio power-save on/off.
      **Reclassified, not measured.** No USB power meter available. Do not
      fabricate numbers. Additive later if a meter is obtained.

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
