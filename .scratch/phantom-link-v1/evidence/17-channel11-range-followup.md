# Channel 11 range follow-up (2026-11-29)

**Scope:** separate experiment after ticket 17 closed. Ticket 17's three-distance
table (2 ft / 4 ft / 6 ft on channel 3) is unchanged and remains the committed
evidence. This note records whether pinning the least-overlapped channel and
keeping the AP radio awake improves range.

## Change under test (commit `9109908`)

- AP pinned to **channel 11** via `cyw43_wifi_ap_set_channel()` — measured as
  least-overlapped in the booth (5 overlapping APs vs 7 on ch1, 8 on ch6, and
  channel 3 auto-pick overlapping 1/2/4/5/6).
- AP power policy pinned to `CYW43_PERFORMANCE_PM` (same as STA).
- Same helper used at boot and by the AP interface-recovery path.

## Result

- Channel confirmed: Windows WLAN scan reports `TMOBILE-1219` on **channel 11**.
- Both boards `link=UP`, shared session `0xb5bf2e5d`, zero auth/crypto errors at
  4 ft immediately after flashing.
- **6 ft: no-go.** User reported the link still drops at 6 ft; 5 ft appears to be
  the practical ceiling in the studio. No 8-minute stability window was run at
  6 ft because the link was already down — consistent with ticket 17's result.
- 5 ft is reported as the user's observed ceiling, not a measured 8-minute
  window; it is not a ticket-17 data point and must not be presented as one.

## Verdict

**No range improvement from channel 11 / AP performance PM in this environment.**
The ceiling is set by the antenna placement (mid-breadboard, no keep-out) and
the busy RF environment, not by the channel or power policy. The change is
harmless and documented, but it does not justify a range claim.

## Decision

Keep the channel-11 build — it is clean, tested at 4 ft, and removes a bad
channel from the equation. Do **not** claim improved range anywhere. The honest
range statement remains ticket 17's: ~4 ft in a busy studio with this antenna
placement; ~5 ft observed ceiling; 6 ft fails.

Any "optimal settings untethered max range" line in ticket 27 must either be
measured in genuinely better conditions (clear antenna keep-out, quiet RF) or
left out. This note is the evidence that channel 11 alone does not provide it.
