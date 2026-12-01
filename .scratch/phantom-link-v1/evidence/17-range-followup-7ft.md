# Range follow-up — successful message at 7 ft (2026-11-30)

## Context

Ticket 17's committed result was: 2 ft and 4 ft held, **6 ft failed** (both
boards LINK DOWN) in the studio/booth with the antenna mid-breadboard, channel
11 after the pinning experiment, USB tethered, and a busy RF environment.

## New observation

User reported a **solid link with a successful message delivery at approximately
7 ft**. Confirmed by the user as a solid link (not flaky) with the message
delivered. Conditions as reported: same rigs, same firmware build (HEAD
`74b875e` line of development), post-UI-final.

## Honest interpretation

This does **not** overwrite ticket 17's table — that data was measured in a
specific setup and remains valid for that setup. This is a new observation with
different (better) conditions or placement, recorded as a follow-up:

- The 6 ft failure was measured during a controlled 8-minute window with the
  antenna mid-breadboard in a crowded booth.
- The 7 ft success is a single user-observed run with the message delivered.
- Possible causes: different antenna orientation/placement, fewer people or
  metal between boards, a quieter RF moment, or simply run-to-run variance at
  the edge of the link budget.

The honest range statement is therefore: **range is variable and environment-
dependent — roughly 4–7 ft in this studio depending on conditions, with 6 ft
having failed in one controlled run and 7 ft having worked in another.** No
single number should be presented as "the range."

## What to do with this

- Do not claim "7 ft range" as a specification.
- Do not claim "6 ft fails" as a universal limit.
- Record both observations as evidence that range is conditional; the
  experiment's purpose was to measure honestly, not to find a flattering number.

## Caveat

This was a user-reported observation, not a logged 8-minute measurement with
frame counters. It is evidence of a working link and delivered message, but not
a decode-rate data point.
