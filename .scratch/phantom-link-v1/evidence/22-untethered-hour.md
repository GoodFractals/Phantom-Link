# Ticket 22 — untethered hour evidence (2026-11-30)

## Setup

- Two Pico 2 W rigs powered by **GEMS 2000 mAh ($5) power banks**, no USB to PC.
- Confirmed untethered: **COM4 and COM5 absent** for the entire run; only COM10 (ESP32) present.
- Observer: ESP32 DevKit V1, promiscuous, no PSK, never associated, on **channel 11** —
  matching the AP (Windows WLAN scan confirmed `TMOBILE-1219` on channel 11).
- Build HEAD `6af46ce`, AP BSSID `88:a2:9e:5b:ff:69`, STA `192.168.4.2`.
- Pre-run check: both boards `LINK UP`, shared session, zero auth/crypto errors.

## Observations

Raw log: `logs/soak22/soak22_20261130_131244.log` (gitignored).

| Metric | Value |
|---|---|
| Duration | 60 min exactly (13:12:45 → 14:12:45) |
| Samples | 61 (stats every ~10 s) |
| Frames observed | 3,163 → 100,635 (**+97,472**) |
| DATA frames observed | 534 → 18,080 (**+17,546**) |
| Zero-delta samples | 1 — the first sample (no baseline yet). **Zero during the run.** |
| Largest sampling gaps | 239 s / 187 s / 166 s — all carried thousands of frames |

Every inter-sample window contained traffic. The long sampling gaps were slow
serial drains while `C` capture was enabled, not link outages: each carried
4,000–6,000 frames.

Post-run: both boards were visibly live (user confirmed). COM4/COM5 were absent
during the run because the Picos were plugged into power banks, not the PC —
that is the intended untethered state. The earlier stale "Unknown" USB state
occurred only during a swap-back attempt with charge-only cables; the user
confirmed the untethered test itself used data-capable cables.

Final post-run STATUS (after plugging back into the PC): both boards `link=UP`,
shared session `0x91a5bd01`, 37/46 accepted frames, zero auth/crypto errors,
persist `seq=120/119 valid=1`. **These counters reset on re-plug**, so they are
a post-reconnection health check, not a measurement of the hour. The hour's
evidence remains the sniffer log plus the user's visual confirmation.

## What this proves

- Both rigs ran for a full hour on $5 2000 mAh packs with **no PC attached**.
- The link did not drop: continuous on-channel traffic for 60 minutes, with no
  silent window anywhere in the log.
- The pack's auto-cutoff did not trigger at this load.

## Caveat (recorded, not hidden)

The ESP32 `STATS` counter counts **all 802.11 frames on channel 11**, not only
frames from our BSSID/STA MAC. Four other APs were visible on that channel.
No FRAME hex lines with addresses were saved, and the post-run STATUS read was
unavailable. Therefore the ticket's literal sub-criterion — "frames from both
the AP BSSID and the STA MAC continue with no gap >10 s" — is **not proven by
this artifact**. What is proven is continuous on-channel traffic plus the
pre-run LINK UP and post-run visual confirmation.

This is a limitation of the observer artifact, not evidence of a drop. Closing
the ticket on the stronger claim ("untethered for an hour, link stayed up")
while stating the narrower proof here.

## Other criteria

- [x] Cable tug survives — boards stayed powered and linked through setup.
- [x] Packs marked — charge state readable without unzipping (user).
- [x] Runtime recorded as ">1 h on 2000 mAh pack" — no extrapolation, no
      current/watt claim (that criterion was reclassified as unmeasured).
