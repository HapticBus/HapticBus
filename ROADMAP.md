# Roadmap

## Phase 0 — Research (now)

- [x] Flydigi Apex 6 Pro: read device info and third-party takeover status over HID (read-only)
- [ ] Flydigi Apex 6 Pro: enable third-party takeover and document what changes
- [ ] Flydigi X-Haptics Engine: map its local API and ownership lease
- [x] Route A: can the vendor engine be fed SFX-only audio from a helper process? **Yes**, confirmed on an Apex 6 Pro in one game on one PC, with music and voice kept out. Long combat sessions and other games are still untested.
- [ ] Route B (optional): capture the HID traffic that drives the voice coils; document the stream format. Only needed to drive the Apex 6 Pro without the vendor's software.
- [x] Nintendo Switch Pro Controller: HD Rumble output prototype. Works over USB and Bluetooth, with update rate and latency measured. One controller, low strength; the high band is still largely untested. See [notes](docs/protocols/nintendo-switch-pro.md).
- [x] Nintendo Switch 2 Pro Controller on Windows: confirm the USB initialisation sequence and low-band HD Rumble 2. One controller, low strength, USB only. See [notes](docs/protocols/nintendo-switch2-pro.md).
- [ ] Nintendo Switch 2 Pro Controller: high band, frequency units and Bluetooth
- [ ] Mod format v1 frozen

## Phase 1 — Minimum viable product (first public announcement)

- [ ] Host app: ring buffer, haptics engine, mod manager, anti-cheat guard
- [ ] First output backend: Flydigi Apex 6 Pro, through the vendor engine (works in a prototype; not part of the host app yet)
- [ ] Second output backend: Nintendo Switch Pro Controller, the first one where HapticBus does the audio-to-haptics step itself
- [ ] One engine adapter (Unreal or Wwise)
- [ ] 2–3 Lv1 mods for popular games
- [ ] Mod repository CI and index

## Phase 2 — Community

- [ ] Mod Studio
- [ ] Output backends: DualSense, XInput, Nintendo Switch 2 Pro Controller
- [ ] Second engine adapter
- [ ] Translations of the host app

## Phase 3 — Coverage

- [ ] Remaining engine adapters (FMOD, Unity)
- [ ] Lv2 mapping UI in Mod Studio
- [ ] Mod format v2 with Lv3 effects
