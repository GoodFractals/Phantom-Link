# UX/UX final sign-off (2026-12-02)

**Status:** closed by the user after a full walkthrough and hardware testing.
Tickets 24, 25, 26, 28 close on this sign-off.

## Verified on hardware by the user

- Main menu and numeric page are pixel-perfect to the user's art, including
  the final SSI-bar geometry, the LINK hollow square, and all box coordinates.
- Splash is centred with the right-bias the user approved; 3 s start pause for
  the received-message marquee feels right.
- RX marquee: 3 s hold at start, readable scroll, loops until screen blank,
  no tail-window flash on loop (a real bug found and fixed during this pass).
- Screen auto-off after 3 min inactivity works, including while a message is
  scrolling (a real bug found and fixed), and wake shows a blank menu with the
  message wiped.
- Three long-press gestures verified: BACK clears the screen, SELECT enters
  blackout, SELECT+BACK tears down. Wake consumes input without typing.
- DELETE/BACK character erasure works after the gesture rework (a real bug
  found and fixed).
- Joystick wake does not move the box (a real bug found and fixed).
- LINK UP / NO LINK states and the filled/hollow indicator are distinguishable.

## Honest note

This sign-off is the user's, not an agent's audit of the old ticket wording.
The tickets were never the spec — the user's pixel-level intent was, and the
walkthrough confirmed the device matches it. Where old ticket checkboxes did
not literally match the final design (e.g. help legend, lock glyph), the user's
judgment governs; no capability is claimed that the hardware does not show.

Ticket 27 (release) remains open; this closes only the UX work.
