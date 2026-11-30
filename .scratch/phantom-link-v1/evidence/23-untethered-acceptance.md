# Ticket 23 — untethered acceptance (2026-11-30)

**Status:** in progress. Fill in from the user's physical run; no numbers yet.

## Setup

- Both Pico 2 W rigs powered by GEMS 2000 mAh packs, no USB to PC.
- Build HEAD `d92ec41`, AP on channel 11, BSSID `88:a2:9e:5b:ff:69`.
- Timer: user's phone stopwatch (visual, from pack power-on to both OLEDs showing LINK).
- No serial console attached during the run — T23/T24 require no PC.

## Run 1

| Item | Value |
|---|---|
| Power-on → both LINK | ___ s (user's stopwatch) |
| Message A→B, 21 glyphs | received: yes / no — content: _________________ |
| Message B→A, 21 glyphs | received: yes / no — content: _________________ |
| Pack LEDs before | AP: ___ / STA: ___ |
| Pack LEDs after | AP: ___ / STA: ___ |
| Photo path(s) | _________________ |

## Run 2 (repeat to rule out a lucky boot)

| Item | Value |
|---|---|
| Power-on → both LINK | ___ s (user's stopwatch) |
| Message A→B, 21 glyphs | received: yes / no — content: _________________ |
| Message B→A, 21 glyphs | received: yes / no — content: _________________ |
| Pack LEDs before | AP: ___ / STA: ___ |
| Pack LEDs after | AP: ___ / STA: ___ |
| Photo path(s) | _________________ |

## Honest boundary

- The boot time is stopwatch-measured by a human, not instrumented. Record the
  number as measured, even if it exceeds 5 s — the criterion is arbitrary and
  the truth is the evidence.
- No claim of "measured current" or "X hours of battery life" — ticket 22
  reclassified those as unmeasured.
- Photos go in `docs/evidence/ui/` (git-tracked), not `logs/` (gitignored).
