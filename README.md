# Phantom Link: Encrypted Wireless Covert Channel [Active - WIP]

Have you ever wanted to use Wi-Fi in the middle of the desert?
Phantom Link is a standalone, encrypted, bidirectional wireless communication device built from scratch using two Raspberry Pi Pico 2 W microcontrollers. 

This project demonstrates low-level hardware hacking, bypassing standard Wi-Fi networking stacks to establish a custom, encrypted UDP link. Messages are encrypted, transmitted over raw 2.4GHz RF, decrypted, and displayed on standalone OLED hardware.

## Architecture

The system operates without a standard Wi-Fi router. The Receiver (RX) acts as a private Access Point, and the Transmitter (TX) connects as a client via a forced static IP to bypass DHCP timing constraints. 

Once the link is established, the TX packages plaintext into a custom C `struct`, encrypts the payload, and blasts it over a custom UDP socket. The RX intercepts the packet, verifies the size and sync word, decrypts the payload, and updates the SPI OLED screen.

## Key Features

*   **Custom Encryption:** Utilizes an XOR cipher (moving to Speck in future updates) to encrypt payloads before transmission.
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

### Untethered: two Pico 2 W rigs on 2000mah power banks, no PC. ESP32 watches as a passive observer.
<img width="1828" height="1828" alt="IMG_20261130_132820000_HDR" src="https://github.com/user-attachments/assets/55cb98d5-1405-4067-a042-a7bbbb7e1cf5" />

<img width="3072" height="3072" alt="IMG_20261101_175008064_HDR" src="https://github.com/user-attachments/assets/de9636a9-d38e-4655-bdd7-4e771551e8ba" />


### [Final Beta] UI/UX With Sony PSP-1000 Joystick Fully Functional
<img width="3072" height="3072" alt="IMG_20261110_190128444_HDR" src="https://github.com/user-attachments/assets/423bf832-ab03-407f-b7ee-3536018320ac" />


### 2.5 second startup screen mockup 128x64 [beta] using Lopaka
<img width="1919" height="1079" alt="Screenshot 2026-11-03 105327" src="https://github.com/user-attachments/assets/71efdb70-433e-48aa-a295-f887d4b67758" />


### 1:1 Pixel Representation achieved using a 1024-byte buffer [Final Beta]
<img width="3072" height="3072" alt="IMG_20261103_192202006_HDR" src="https://github.com/user-attachments/assets/6170b1bc-dd5d-44b3-99db-df62017fa892" />


### Custom variable-width font mapping for embedded OLEDs. Moving beyond standard ASCII blocks for a 1:1 pixel-perfect UI 512x8
<img width="1919" height="1079" alt="Screenshot 2026-11-13 183953" src="https://github.com/user-attachments/assets/e14f2639-0afc-4156-8ec6-10a791d84336" />


### Custom flash_pico Skill + Serial Port Monitoring MCP Server = Hands-Free Firmware Re-Flashing
<img width="1919" height="1079" alt="Screenshot 2026-11-21 203125" src="https://github.com/user-attachments/assets/adfc2f2a-0ad1-4ec4-812f-9ad50754c9c8" />




## Roadmap

- [x] Establish encrypted UDP link over private AP.
- [x] Develop custom SPI OLED driver and PNG-to-C pipeline.
- [x] Implement T9 text-input UI (Alpha/Numeric states) with joystick navigation.
- [x] Create manual sprites for each typable character and symbol for custom font insertion [single-pass].
- [x] Implement button functionality and menu wrap-around logic.
- [x] Upgrade payload encryption to Speck CTR + CMAC (encrypt-then-MAC, verify before decrypt).
- [x] Add ChaCha20-Poly1305 as a verified compile-time suite option.
- [x] Add X25519 forward secrecy with a fresh key pair per session.
- [x] Add a per-frame key ratchet and ECDH-derived header masking.
- [x] Add replay window, tamper rejection, wrong-PSK `AUTH FAILED`, and BSSID identity binding.
- [x] Add remote zeroization on BYE, watchdog recovery, and STATUS counters that survive a power cycle.
- [x] Prove the session state machine with TLC+ and the wire arithmetic with Z3.
- [x] Run a 24-hour soak: 288 cycles, one session, zero resets.
- [x] Measure SFO decode rate at three distances; report the worst result (6 ft fails, 4 ft holds).
- [x] Verify hardware crypto acceptance: replay, tamper, wrong PSK, and a no-PSK RF capture with zero plaintext.
- [x] Get open-source review: machine-assisted findings published in ticket 37; public human-review offer in PR #2.
- [ ] Finalize the custom UI: splash, main menu, numeric page, and legibility photos.
- [ ] Package into enclosures, tidy wiring, and prove untethered operation on 2000 mAh packs with an ESP32 observer.
- [ ] Cut the `v1.0` tag with `SHA256SUMS` and record an uncut demo video outdoors.
- [ ] Publish: README, protocol note, claims ledger, and release notes match the shipped hashes.

**Scope note:** the SFO channel is application-layer telemetry, not MAC-layer steganography. No covertness is claimed. Antenna traces and OTP hardening are deliberately out of scope — modifying the certified module or burning irreversible OTP would trade real reliability for a marginal gain.
