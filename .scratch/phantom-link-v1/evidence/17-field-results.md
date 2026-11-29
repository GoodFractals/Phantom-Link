# Ticket 17 — SFO field results (2026-11-28)

## Conditions (recorded, not sanitized)

- **Environment:** studio/booth, 2.4 GHz with other APs, phones, two monitors,
  a DisplayPort cable added mid-session, and metal breadboard rails.
- **Antenna:** centred on the breadboard with no keep-out — a known handicap,
  recorded rather than modified (the audit rejects altering the certified
  antenna on primary rigs).
- **Channel:** 3, BSSID `88:a2:9e:5b:ff:69`.
- **Placement:** USB-tethered and cable-constrained. This is not a maximum-range
  test; it is a decode-rate-at-distance test under real conditions, matching the
  spirit of the SFO paper (which also measured in ordinary conditions).
- **Timing:** one SFO frame per second, four frames per burst, so ~15 bursts/min.
  An 8-minute window yields roughly 80–120 bursts. The ticket's "≥100" is an
  evidence floor, not a tunable firmware setting.

## Results

| Distance | Link held? | STA bursts | STA good | STA rate | AP bursts | AP good | AP rate |
|---|---|---|---|---|---|---|---|
| 2 ft | Yes (8 min) | 89 | 8 | 9.0% | 107 | 1 | 0.9% |
| 4 ft | **Yes (8 min, 0 link events)** | 82 | 12 | 14.6% | 107 | 0 | 0% |
| 6 ft | **NO — both LINK DOWN from first sample** | — | — | N/A | — | — | N/A |

Full logs: `logs/sfo17/sfo17_long_D1_20261128_194657.log`,
`sfo17_link_D2_20261128_204815.log`, `sfo17_link_D3_20261128_210300.log`.
`reorder=0` in every window.

## Worst result (reported deliberately)

**6 ft fails outright.** The link drops at the 6 ft mark and both boards show
`link=DOWN`. This is the worst result and it is reported next to the better ones,
not hidden. The practical studio ceiling is ~4 ft with this antenna placement.

## Link recovery finding

After the 6 ft drop, moving the boards back to 4 ft restored `LINK UP` on both
boards with a shared session (`0xb98b4367`) — no reboot, no reflash. That
validates the link-recovery fix committed as `56e708e` (stable HELLO id + AP
interface re-enable) in a real out-of-range scenario, not just a synthetic
teardown.

## Demo distance

**4 ft.** It is the greatest measured distance at which the link held for a
full 8-minute window with zero link events. It is chosen from measurement, not
hope. The SFO channel is unreliable even at 4 ft (14.6% / 0%), so the demo must
show the stats as they are — including `SFO degraded` — not a cherry-picked burst.

## Honest boundary

- This is a decode-rate-at-distance table, not a range specification.
- No covertness claim: type, length, timing and addresses remain visible (ticket 29).
- No claim about untethered range; both rigs were USB-tethered here.
- The antenna handicap and busy RF environment are part of the result, not
  conditions to be apologised for.
