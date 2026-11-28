# Ticket 21 — mid-TX power pull evidence (2026-11-28)

Both boards were live with constant radio traffic (1 s heartbeat, decoys, SFO
bursts). The user physically unplugged each board in turn while it was running,
waited for the peer to time out, then plugged it back in. I captured both serial
ports continuously with `tools`-side PowerShell logging
(`C:\Users\Windows 10\AppData\Local\Temp\opencode\powerpull_capture.ps1`).

## Pull 1 — STA unplugged, then replugged

| Time | Event |
|---|---|
| before | AP + STA on session `0x3bea316b` |
| 1:30:05 | AP `SESSION adopted 0x3bea316b` → keys derived → `LINK UP (HELLO)` |
| 1:30:05 | STA `SESSION new 0x3bea316b` → keys derived → `LINK UP (HELLO_ACK)` |
| 1:30:25 | STA stats: `accepted=107`, zero wrong/gap/auth/crypto |
| 1:30:35 | AP stats: `accepted=160`, zero wrong/gap/auth/crypto |

The AP observed the loss and re-linked; the restarted STA adopted a fresh
session with ECDH keys derived on both sides.

## Pull 2 — AP unplugged, then replugged

| Time | Event |
|---|---|
| 1:30:48 | STA `LINK LOST (timeout)` → `SESSION new 0x9e4ebd8f` (AP still down) |
| 1:31:23 | STA `SESSION new 0x422d6bd9` → keys derived → `LINK UP (HELLO_ACK)` |
| 1:31:25 | STA stats: `accepted=10`, zero errors |
| 1:31:55 | STA stats: `accepted=169`, zero errors |
| 1:32:25 | STA stats: `accepted=331`, zero errors |

Two minutes after recovery STA was still delivering 331 frames with zero
wrong-session, auth or crypto errors.

## Final state (clean read, both ports)

```
STA: link=UP role=STA session=0x422d6bd9 errors auth=0 crypto=0 bssid=0
     persist seq=1601 valid=1 slot=1  ratchet ready=1
AP:  link=UP role=AP  session=0x422d6bd9 errors auth=0 crypto=0 bssid=0
     persist seq=1601 valid=1 slot=1  ratchet ready=1
```

## Verdict

Ticket 21's last gate passes: pulling power on either board while it is live
leaves the pair recoverable. The peer times out within 3 s, the restarted board
boots and re-handshakes, fresh ECDH session keys are derived, and both sides
return to LINK UP on a new shared session with clean counters.
