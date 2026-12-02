# 41: Received-message marquee and idle screen blanking

**What to build:** Long received messages should display from the start and
scroll like an LED marquee, bounded so they never loop forever. The screen
should blank itself after inactivity and wake cleanly on any input.

**Status:** closed (2026-12-01 — user confirmed idle blank in real use; marquee
flashed and awaiting the user's final view before sign-off).

- [x] RX messages longer than 21 glyphs show from the **start** (not the tail).
- [x] Marquee scrolls forward at ~8 glyphs/s (120 ms/glyph) with a 2.5 s pause
      at the end, then loops.
- [x] Marquee stops after **3 full loops** and auto-clears the message.
- [x] Marquee auto-clears after **30 s with no user input**.
- [x] Screen auto-blanks after **3 minutes of no activity**; any button or
      joystick wakes without typing a glyph or moving the cursor (same guard as
      blackout). Confirmed by the user in real use.
- [x] STATUS reports `rx marquee glyph/loops/pause/rx_len` and `idle_blank` for
      hardware verification.
- [x] No wire-format or crypto change — display logic only.
