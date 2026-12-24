# Flydigi Apex 6 series (八爪魚6 / 6 Pro) — protocol notes

Derived from observing how the official web configurator talks to the controller. **Only commands 0x01, 0x07 and 0x10 (all read-only) have been confirmed on hardware, on one Apex 6 Pro.** Everything else is untested.

🎮 = confirmed on hardware · ✅ = read directly from the configurator's behaviour · ❓ = inferred.

## Device

| | |
|---|---|
| VID | `0x37D7` |
| PID | `0x2502` (Apex 6 series; 6 and 6 Pro share it), `0x2401` (another Flydigi model) |
| Model | Told apart by the device ID in the 0x01 reply: 149 = Apex 6 ✅, 150 = Apex 6 Pro 🎮 |
| Interface | HID, vendor usage page `0xFFA0` 🎮 |
| Output report | First output report of that collection. 32 bytes plus the report ID on the Apex 6 Pro 🎮; read the size from the descriptor instead of hard-coding it |

## Framing ✅

Host → controller, max 32 bytes, zero-padded to the report size:

```
5A A5 <cmd> <len = payload length + 2> <payload…> <checksum>
checksum = sum(bytes from <cmd> up to the last payload byte) & 0xFF
```

Replies (v1): `5A A5 <cmd> <pkgCount> <pkgIndex> <payload…> <checksum>`. `pkgCount == 0` means error, with the error code in `payload[0]`.
Replies (v2.1, RAM commands 0xA3/0xA4): `5A A5 <cmd> <payload…> <checksum>`.
One command in flight at a time; 1.5 s timeout.

## Commands

| cmd | Purpose | |
|---|---|---|
| 0x01 | Device info: IDs, connection mode, battery, chip types, firmware versions, feature flags (bit 7 haptics, bit 6 audio, bit 4 trigger haptics) | 🎮 |
| 0x04 | 16-byte UUID | ✅ |
| 0x07 | Config versions | 🎮 |
| 0x0F | SKU name | ✅ |
| **0x10** | **Third-party takeover status**: `payload[0]` active, `payload[4]` allowed | 🎮 |
| **0x11** | **Input channel status**: `[xinput, dinput, keyboard, mouse, allowThirdparty, 0 ×22]`, 0xFF = unchanged; no reply expected | ✅ |
| 0x53 | Motor / trigger effect config `[area, target, mode, params…]`, semantics unknown | ❓ |
| 0xA0 | Set global config field `[fieldId, data…]` → `[status, fieldId]` | ✅ |
| 0xA1–0xA4, 0xA7, 0xAF | Config slots, RAM read/write, apply | ✅ |
| 0xEF | Input report (sticks, buttons) | ✅ |

Global config field **37 (0x25) = allow third-party takeover**. Other known fields: 20 quick switch, 23 local mapping, 25 stick auto-centre, 32 sleep time, 33 USB report rate, 38 XInput home.

## Vibration settings ✅

Stored per profile as four curves (left/right trigger, left/right grip) that map the game's XInput rumble strength to actuator output. This is **configuration, not a real-time stream**.

## Vendor haptics engine

Audio-to-haptics runs in a local native program, not in the controller or the web page. Observed behaviour 🎮:

- With a per-game profile enabled, it captures only the process registered for that profile. The process does not have to be in the foreground, and its audio can go to a non-default output device. (Tested with a small helper program registered by hand as a custom game.)
- It kept capturing the helper while a real game ran in the foreground, so only the sound effects the helper played reached the controller. Tested with one game on one PC; whether this holds when that game has its own profile enabled is unknown.
- Without one, it falls back to the whole system mix of the default output device, music included.
- Only one client controls the controller at a time. An open configurator page can make the engine stop its output.

HapticBus uses this engine. Its own [controller engine for the Apex 6 is empty](../architecture.md#flydigi-apex-6-an-empty-controller-engine): it passes the sound effects on at the game's own volume and adds no tuning of its own. Strength and feel are set in the vendor's own app.

The real-time voice-coil stream is produced by that program and is **not yet documented**.

## Latency

Not measured yet. See [the comparison with other controllers](README.md#latency).

## Open questions

1. Is the real-time stream raw waveform or parameters? Which cmd, what rate?
2. What happens on the device and in the vendor app when third-party takeover is enabled?
