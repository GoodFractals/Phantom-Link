# 40: Screen blackout and message clear gestures

**What to build:** Three deliberate long-press gestures, plus a blackout mode
that blanks the OLED while the radio, crypto, and receive path stay live.

**Status:** closed (2026-12-01 — user regression-tested all three gestures on
both boards; OLED blanking, wake-on-input, clear, and teardown all confirmed).

- [x] Hold **BACK for 3 s** clears the screen — draft, received message, and TX
      notice are zeroized; the gesture does not type a glyph.
- [x] Hold **SELECT for 3 s** enters blackout — OLED goes dark while LINK stays
      UP and the receive/crypto path continues. `STATUS` reports `ui blackout=1`.
- [x] Hold **SELECT + BACK for 3 s** performs clean teardown — BYE sent, link
      drops, both sides zeroize. Replaces the old 2.5 s SELECT+(DELETE|BACK)
      chord; DELETE is no longer part of teardown.
- [x] Any joystick movement or button press wakes from blackout to the main
      menu without the wake input selecting a character (PC-sleep semantics).
- [x] Short presses still behave normally: SELECT taps/selects, DELETE/BACK
      erase one glyph. Long holds consume the press so no glyph is typed.
- [x] No protocol or timing constant touched — gestures use the existing input
      tick and a 3 s threshold; wire format unchanged.
- [x] Regression tested on hardware by the user after flashing.

## Honest boundary

Blackout hides the screen; it does **not** make the device silent. Decoys,
heartbeats and SFO traffic continue on the air. Call it "screen blackout /
shoulder-surfing defence", not "covert mode". The radio still transmits.

## Implementation note

`button_pressed()` now records `press_ms` and fires short actions on release,
so a 3 s hold never types a character before its long action. The two-button
chord is checked before the single-button holds consume the SELECT press —
otherwise blackout would mask teardown.
