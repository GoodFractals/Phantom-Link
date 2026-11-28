# Review request — Phantom Link v1 (ticket 37)

**This is an invitation, not a claim.** If you review this work and publish
findings, you will be named here with the date — and only then may any doc say
"reviewed". Nothing in this repository claims independent review today.

## What I am asking

A skeptical read of the crypto design and the claims it supports. I care most
about three things:

1. A concrete way to break confidentiality, authenticity or replay protection
   that our tests miss — with a reproducer, not a hypothetical.
2. A claim in `docs/teach/lessons/0003-the-claims-ledger.html` whose PROVEN or
   INFERRED line is too generous, or a BOUNDARY that is too weak.
3. A flaw in the reasoning of the machine-assisted pass published in
   `.scratch/phantom-link-v1/issues/37-independent-review.md`.

Style, naming and feature suggestions are welcome but lower priority. This is
a review of claims and security boundaries, not a redesign.

## Where to start

- `docs/REVIEW_PACK_37.md` — source identity, file map, eight targeted questions.
- `docs/teach/lessons/0003-the-claims-ledger.html` — 39 tickets with acceptance
  gates, PROVEN / INFERRED / BOUNDARY.
- `docs/teach/reference/claims-brag-sheet.html` — the plain-English claims.
- `docs/verification/README.md` — what TLA+, Z3 and CBMC actually prove.
- `.scratch/phantom-link-v1/issues/37-independent-review.md` — machine findings.

## Boundaries already documented (please check these too)

- PSK is compiled into flash and extractable by anyone with physical access.
- Forward secrecy protects recorded sessions, not live impersonation by a
  PSK holder.
- The confirm tag binds 8 of 32 public-key bytes; the rest is implicitly
  authenticated by the DATA tag.
- The header is CTR-masked with session-derived keys, not separately
  AEAD-encrypted on the wire; the mask keystream repeats within a session.
- The 8-byte tag gives a `2^-64` forgery bound, not 128-bit authentication.
- SFO is application-layer telemetry, never MAC-layer covertness.
- No OTP, secure boot, debug lock or hardware encryption is enabled.
- "Untethered" and "24 h battery runtime" are separate open gates; the 24 h
  soak was cable-connected.

## How to respond

Comment anywhere on this PR, or open an issue. Informational findings count —
please publish them even if they are minor. I will reply to every comment here
and record the outcome in ticket 37.
