# 27: Refresh audit, protocol note, demo video, release

**What to build:** A refreshed audit against the shipped build, a two-page protocol note, an uncut demo video, and tagged releases where both the plaintext fallback and v1.0 build.

**Blocked by:** 26

**Status:** closed (2026-12-04 — v1.0 released)

- [x] Audit claims match the shipped artifacts and hashes.
      Release revision `e8b0089`, boot banner `5978530d`. Authoritative hashes in
      `SHA256SUMS`: `phantom_link_ap.uf2` = `809208F7ED6F9D86E2FFCCAE098E1F50B87DBC10E0991DF5D3B5BA2E2BFD9C8A`,
      `phantom_link_sta.uf2` = `B7F759DE1C1A736FB241DE01E484CB58429CCDDF443A7F9CAA75BBF82DB9077A`.
      Published as `docs/print/phantom-link-datasheet.pdf` (PL-DS-002) and
      `docs/print/phantom-link-test-report.pdf` (PL-TR-001), both regenerated from
      source on 2026-12-04.

- [x] The protocol note covers the frame, key schedule, and the SFO caveat
      (`docs/PROTOCOL_NOTE.md`).

- [x] Clean-checkout build verified.
      A fresh worktree at annotated tag `v1.0` (commit `b8ec881`) configured and
      built both targets with zero warnings using Pico SDK 2.3.1, Ninja 1.13.2
      and Arm GNU Toolchain 14.2. Boot banner hash re-derived as `5978530d`,
      matching the release. Path-dependent UF2 hashes differ from the working
      build, as expected; the banner depends only on `firmware/main.c`.

- [x] Release UX verified on hardware by the user on 2026-12-04.
      Four SSI bars isolated to their exact baked pixels: no link clears all
      four, maximum link shows all four. Joystick uses hysteresis plus a
      100 ms stability debounce: one box per flick, no auto-repeat. The numeric
      quote glyph renders as the user's two-pixel vertical tick. Host asset
      validation remains `HOST VALIDATION: PASS`.

- [x] Final range note recorded honestly.
      Controlled indoor results remain 2/4 ft holds, 6 ft mixed, 7 ft single
      observation. An unconfirmed outdoor observation of roughly 50 ft in a
      quiet garden was recorded as a field note, not a measurement, because no
      frame counters were captured at that distance.

- [x] Release crypto scope settled.
      Original criterion for a `poc/plaintext-v1` tag was replaced by the
      shipped scope: v1 ships on Speck CTR+CMAC, with ChaCha20-Poly1305 as a
      hardware-verified compile-time option. No plaintext release artifact is
      advertised or required.

- [x] Launch evidence published without hiding failures.
      Original criterion for an uncut talking-head demo video was replaced by
      the user's photo-led launch decision: two final field photos are in the
      README gallery, the written post states findings and limitations, and no
      cut conceals a failure because no failure-cut video exists.

- [x] Next-context prompt closed as user-owned.
      The following project is deliberately out of scope for Phantom Link and is
      managed by the user; it is not a release blocker.

**Gate status:** All release criteria are closed. Phantom Link v1.0 is tagged,
hashed, documented, built from a clean checkout, and published with an honest
account of scope and limitations.
