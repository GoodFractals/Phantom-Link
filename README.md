# Phantom Link: Encrypted Wireless Covert Channel [Active - v1.0]

Have you ever wanted to use Wi-Fi in the middle of the desert?
Phantom Link is a standalone, encrypted, bidirectional wireless communication device built from scratch using two Raspberry Pi Pico 2 W microcontrollers.

*Covert* here uses the everyday sense: the message content is not openly readable. The link itself is not hidden — SSID, BSSID, frame sizes, and timing are visible, and the CYW43 MAC/PHY is untouched. This is not a steganographic covert channel.

Built on the public Pico SDK interfaces over a proprietary Wi-Fi firmware blob, every security property lives in our own protocol layer above it. Messages are encrypted, framed, sent over UDP, decrypted, and rendered on standalone OLED hardware.

## Homage to StegoFrameOrder

Phantom Link was inspired by [StegoFrameOrder](https://pmc.ncbi.nlm.nih.gov/articles/PMC8471875/) (Sawicki et al., 2021), which hides data in the **order of 802.11 MAC frames** using non deterministic MAC behavior. Typical obfuscation puts the secret somewhere inside the traffic: in the payload bytes, in padding that masks length, in extra injected packets, or in the timing between packets. Each of those leaves a fingerprint because it changes something an observer can measure. StegoFrameOrder does none of that. It leaves frame contents, sizes, addresses, and the timing envelope looking ordinary, and encodes the message in the permutation of frames that are being sent anyway. The bits live in the sequence, not in the frames. That requires monitor mode and raw frame injection: the CYW43439 firmware blob exposes neither, so the original mechanism is impossible on this hardware. Phantom Link therefore rebuilds the idea one layer up: four fixed length UDP frames carry one nibble in their arrival order at the application layer. It is a homage, not a covertness claim.

We pay homage to it one layer up: an **application layer telemetry channel** where four small UDP datagrams carry one nibble by their arrival permutation, repeated three times with a CRC8 per burst. A failed burst degrades gracefully: it is logged as `SFO degraded` and never blocks or reorders a user message. This is a deliberate, documented translation of the idea to a platform that cannot touch the MAC layer.

## Architecture

The system operates without a standard Wi-Fi router. The Receiver (RX) acts as a private Access Point, and the Transmitter (TX) connects as a client via a forced static IP to bypass DHCP timing constraints. 

Once the link is established, the TX packages plaintext into a framed datagram, encrypts the payload, and sends it over UDP. The RX verifies framing, CRC, session ID, and replay window, decrypts the payload, and updates the SPI OLED screen.

## Key Features

*   **Layered Cryptography:** Speck128 CTR + CMAC default with ChaCha20-Poly1305 as a compile-time option; ephemeral X25519 forward secrecy, a per-frame key ratchet, and ECDH-derived header masking. Replay window, tamper detection, and BYE zeroization are verified on hardware.
*   **Custom Packet Structs:** Packets are packed with `__attribute__((packed))` to ensure byte-for-byte alignment across the link.
*   **Pixel-Perfect UI Pipeline:** Developed a custom Python/ImageMagick pipeline to convert 128x64 PNG assets into 1024-byte C-arrays, bypassing bloated graphics libraries and achieving a true 1:1 pixel ratio on the SH1106 OLED.
*   **Hardware Interfacing:** Custom SPI driver written from scratch for the OLED, and analog joystick input via the ADC.

## Tech Stack

*   **Language:** C (C11)
*   **SDK:** Raspberry Pi Pico SDK
*   **Networking:** lwIP (Lightweight IP) stack, UDP
*   **Build System:** CMake (compiled entirely in WSL Ubuntu)
*   **Hardware:** 2x Pico 2 W, 2x Inland 1.3" SH1106 SPI OLEDs, 2x Sony PSP 1000 analog joysticks, breadboards, buttons.

## Gallery

### Phantom Link v1.0 in the field: both Pico 2 W rigs linked untethered in the garden.
<img width="3072" height="3072" alt="Phantom Link v1.0 in the garden" src="docs/evidence/field/the-one.jpg" />


### Final v1.0 close up: the received message marquee and linked status HUD on the shipped firmware.
<img width="3072" height="3072" alt="Phantom Link v1.0 received message marquee" src="docs/evidence/field/bobby-up-close.jpg" />


### Final UI/UX before wire cleanup: both boards on Sony PSP-1000 joysticks, showing the pixel-perfect T9 menu.
<img width="3072" height="3072" alt="final uiux" src="https://github.com/user-attachments/assets/340d38be-0b25-482c-be63-6c836b011fa2" />


### Untethered: two Pico 2 W rigs on 2000mah Power Banks, no PC. ESP32 Watches as a Passive Observer.
<img width="1828" height="1828" alt="IMG_20261130_132820000_HDR" src="https://github.com/user-attachments/assets/55cb98d5-1405-4067-a042-a7bbbb7e1cf5" />


### 2.5 second startup screen mockup 128x64 [beta] using Lopaka
<img width="1919" height="1079" alt="Screenshot 2026-11-03 105327" src="https://github.com/user-attachments/assets/71efdb70-433e-48aa-a295-f887d4b67758" />


### 1:1 Pixel Representation achieved using a 1024-byte buffer [Final Beta]
<img width="3072" height="3072" alt="IMG_20261103_192202006_HDR" src="https://github.com/user-attachments/assets/6170b1bc-dd5d-44b3-99db-df62017fa892" />


### Custom variable-width font mapping for embedded OLEDs. Moving beyond standard ASCII blocks for a 1:1 pixel-perfect UI 512x8
<img width="1919" height="1079" alt="Screenshot 2026-11-13 183953" src="https://github.com/user-attachments/assets/e14f2639-0afc-4156-8ec6-10a791d84336" />


### v1.0 System Overview from Printed Datasheet
<img width="3072" height="3072" alt="Phantom Link v1.0 system overview" src="docs/evidence/field/system-overview.jpg" />


### Custom flash_pico Skill + Serial Port Monitoring MCP Server = Hands-Free Firmware Re-Flashing
<img width="1919" height="1079" alt="Screenshot 2026-11-21 203125" src="https://github.com/user-attachments/assets/adfc2f2a-0ad1-4ec4-812f-9ad50754c9c8" />




## Roadmap

### Foundation — one source, two boards

- [x] Build one `firmware/main.c` with two CMake targets; `IS_AP` selects only the Wi-Fi role.
- [x] Establish an encrypted UDP link over a private WPA2 AP with static addressing (the SDK AP build has no DHCP server).
- [x] Learn the peer address from received datagrams and bind the STA to the enrolled AP BSSID.
- [x] Develop a custom SPI OLED driver with a page-major framebuffer and a PNG-to-C art pipeline.
- [x] Implement T9 text input on both Alpha and Numeric pages, with joystick navigation and multi-tap timing.
- [x] Draw the full 49-code alphabet from hand-authored font sprites; support scrolling for long messages.
- [x] Implement SELECT / DELETE / BACK, menu wrap-around, and the two-button teardown chord.
- [x] Add three long-press gestures: BACK clears the screen, SELECT enters OLED blackout (radio stays live), SELECT+BACK tears down; any input wakes from blackout.
- [x] Round-trip a 21-glyph message under 10% induced loss; bound retransmits with ACK-based recovery.

### Crypto — layered from the primitive up

- [x] Implement Speck128/128 CTR + CMAC with published KAT vectors and RFC 4493 CMAC tests.
- [x] Use encrypt-then-MAC with verify-before-decrypt and a constant-time tag compare.
- [x] Add role-based directional keys from a CMAC KDF, with domain-separated labels.
- [x] Add ChaCha20-Poly1305 as a verified compile-time suite option (`PHANTOM_USE_AEAD`).
- [x] Add ephemeral X25519 per session (mbedTLS), with a fresh key pair on every handshake after a recovery fix.
- [x] Mix the ECDH shared secret, PSK, and session ID into traffic keys via a two-stage KDF.
- [x] Add a per-frame key ratchet with an 8-slot wrap-aware window; restore ratchet state on failed authentication.
- [x] Add forward secrecy to the shipped build: a leaked PSK cannot decrypt recorded sessions.
- [x] Add ECDH-derived CTR masking for session ID / seq / ack, with a clear-prefix key selector.
- [x] Add a key-confirmation tag on HELLO / HELLO_ACK; wrong PSK produces `AUTH FAILED`, no LINK UP.
- [x] Add replay-window rejection, tamper detection, and distinct `duplicate` / `stale` / `wrong` / `crypto` counters.
- [x] Add zeroization on BYE and peer-BYE, wiping keys, ECDH state, and all message plaintext copies.
- [x] Add an 8 s watchdog that recovers a forced hang, and STATUS counters persisted to flash across power cycles.

### Hardware acceptance — measured, not asserted

- [x] Pass T2–T12 on both boards with framed messages and archived serial logs.
- [x] Capture the RF link with a password-less ESP32 sniffer: 73 DATA frames, zero plaintext hits.
- [x] Verify replay, tamper, and wrong-PSK rejection on hardware with matching counters.
- [x] Prove 20/20 restart recoveries (10 AP + 10 STA) with fresh sessions and bounded backoff.
- [x] Run a 24-hour soak: 288 cycles, one session, 447k+ frames, zero resets or crypto errors.
- [x] Pull power from each board mid-traffic and confirm re-link after moving back into range.
- [x] Run a wide-area sanity check: 2 ft and 4 ft hold, 6 ft fails — worst result reported, not hidden.
- [x] Pin the AP to the least-overlapped channel and document that it does not extend the antenna-limited range.

### Verification — model proofs plus physical evidence

- [x] Check the session state machine exhaustively with TLA+/TLC (13 states, five invariants).
- [x] Prove wire bounds and serial-number arithmetic with Z3 (seven properties).
- [x] Stage a CBMC harness for frame decode bounds (not run: Windows installer failed — recorded honestly).
- [x] Publish machine-assisted security findings and fix the two high-severity issues it found.
- [x] Publish a public human-review offer (PR #2) without claiming the work was reviewed.
- [x] Write a claims ledger tying every asserted capability to a ticket, a proof, and a boundary.

### Remaining — the closing stretch

- [x] Finalize the numeric page art and the firmware/art SSI-bar conflict; capture arm's-length legibility photos.
- [x] Verify LINK UP vs NO LINK states on hardware: no link clears all four SSI bars; linked state shows 2 to 4 bars from measured RSSI.
- [x] Tidy both rigs' wiring and package them for the untethered demo. Zipties, heat shrink, and a pack powered run straight out of a backpack were verified by the user.
- [x] Verify link at 6 ft — a controlled 8-minute run held `LINK UP` with continuous traffic (15.2% STA / 100% AP SFO decode). A 21-glyph message also delivered successfully at ~7 ft.
- [x] Record an outdoor range observation: roughly 50 ft in a quiet garden, unconfirmed without frame counters. It is a field note, not a specification.
- [x] Complete the one-hour untethered run observed by the ESP32 sniffer on both boards' traffic.
- [x] Complete untethered acceptance: cold boot to LINK UP in about 11 s (the original 5 s target was recorded as not met), a 21-glyph message both ways, repeated once.
- [x] Cut the `v1.0` annotated tag, write `SHA256SUMS`, and rebuild both targets from a clean checkout with zero warnings.
- [x] Publish photo-led launch evidence instead of a talking-head demo video; no cut conceals a failure.
- [x] Publish: README, protocol note, claims ledger, datasheet, test report, and ticket 27 all match the shipped hashes.

**Scope note:** true MAC-layer StegoFrameOrder is not claimed — the CYW43439 exposes only normal STA/AP interfaces, so this is a respectful application-layer homage, not the original technique. The SFO channel carries telemetry only; it never gates message delivery. Antenna traces and OTP hardening are deliberately out of scope — modifying the certified module or burning irreversible OTP would trade real reliability for a marginal gain.
