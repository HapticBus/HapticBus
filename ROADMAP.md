# Roadmap

## Phase 0 — Research (now)

- [x] Flydigi Apex 6 Pro: read device info and third-party takeover status over HID (read-only)
- [ ] Flydigi Apex 6 Pro: enable third-party takeover and document what changes
- [ ] Flydigi X-Haptics Engine: map its local API and ownership lease
- [x] Route A: can the vendor engine be fed SFX-only audio from a helper process? **Yes**, confirmed on an Apex 6 Pro in one game on one PC, with music and voice kept out. Long combat sessions and other games are still untested.
- [ ] Route B (optional): capture the HID traffic that drives the voice coils; document the stream format. Only needed to drive the Apex 6 Pro without the vendor's software.
- [ ] Nintendo Switch Pro Controller: HD Rumble output prototype (the protocol is fully documented by the community, which makes it a candidate for the first backend that does not rely on a vendor engine)
- [ ] Nintendo Switch 2 Pro Controller on Windows: confirm the USB initialisation sequence and the HD Rumble 2 encoding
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
