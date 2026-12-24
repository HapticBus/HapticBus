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

## Phase 1 — First release

The first release comes when all four kinds of controllers below work: Flydigi Apex 6, Nintendo Switch Pro, Sony DualSense and Xbox (XInput). There will be no trial version before that.

- [ ] Host app: ring buffer, haptics engine, mod manager, anti-cheat guard
- [ ] Flydigi Apex 6 Pro: hand the sound effects to Flydigi's engine, so its controller engine stays empty (works in one game; not released yet)
- [ ] Controller engine for the Nintendo Switch Pro Controller, built on the shared haptics engine (first version used in one game; not released yet)
- [ ] Controller engine for the Sony DualSense
- [ ] Controller engine for XInput controllers (Xbox and compatibles)
- [ ] First engine adapter: XAudio2 2.9 (used in one game; not released yet)
- [ ] 2–3 Lv1 mods for popular games
- [ ] Mod repository CI and index

## Phase 2 — Community

- [ ] Mod Studio
- [ ] Controller engine for the Nintendo Switch 2 Pro Controller
- [ ] Second engine adapter used in a game
- [ ] Translations of the host app

## Phase 3 — Coverage

- [ ] Other engine adapters: XAudio2 2.7, FMOD Core, FMOD Ex, Wwise, CRI ADX2, Unity's built-in audio, Serious Engine, SCREAM/NCA (built, only tested outside games)
- [ ] Engine adapter for Unreal Engine's own audio
- [ ] Lv2 mapping UI in Mod Studio
- [ ] Mod format v2 with Lv3 effects
