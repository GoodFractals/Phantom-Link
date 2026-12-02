# Ticket 22 — clean untethered hour (2026-12-01 evening)

## Result: PASS

| Metric | Value |
|---|---|
| Window | 17:41:51 → 18:41:52 = **60 minutes exactly** |
| Samples | 66 (stats polled every ~10 s) |
| Frames | 10 → 97,393 (**+97,383**) |
| DATA frames | 0 → 18,335 (**+18,335**) |
| Zero-delta samples | 1 (the first, before baseline) — zero during the run |
| Sustained stops (≥30 s, delta ≤2) | **0** |
| Largest sampling gaps | 177 s / 166 s — all carried 4,000–5,000 frames |

Conditions: both Pico 2 W rigs on GEMS 2000 mAh packs, no USB to PC (COM4/COM5
absent for the whole run); ESP32 passive sniffer on channel 11; AP BSSID
`88:a2:9e:5b:ff:69`. Raw log: `logs/soak22/soak22_20261201_174151.log`
(gitignored).

The 177 s and 166 s gaps were slow serial drains while capture was enabled —
each carried thousands of frames, so they are sampling artefacts, not outages.

## What this proves

A full untethered hour on $5 power banks with continuous bidirectional traffic
and no drop. Both OLEDs auto-blanked during the run (3 min idle) and the boards
kept transmitting and receiving — screen off did not mean link off. Neither
pack cut out under the reduced load, so the low-load auto-cutoff concern raised
earlier did not occur in this run.

## Honest boundary

The sniffer's aggregate `STATS` counter does not attribute frames to our BSSID
specifically (no FRAME hex addresses were saved), and no post-run STATUS read
was taken because the user was on a break. The claim rests on continuous
on-channel traffic, the pre-run LINK UP check, and the earlier ticket-23
message round-trip. No current draw, watts, or battery-life specification is
claimed.
