# Nintendo Switch 2 Pro Controller — HD Rumble 2 notes

The encoding and setup come from open-source drivers and community research (see [Sources](#sources)). The measurements were made on **one controller, over USB only**, at low strength, on Windows 11.

🎮 = confirmed on hardware · 📄 = from the sources, not measured by us · ❓ = inferred

## Device

| | |
|---|---|
| VID / PID | `057E:2069` 🎮 |
| Tested firmware | 2.1.9 |
| Interface 0 | HID: input reports and rumble 🎮 |
| Interface 1 | Vendor bulk endpoints `0x02` / `0x82`, 64 bytes: setup commands 🎮 |
| Windows driver | WinUSB is installed for interface 1 automatically. No driver replacement tool is needed 🎮 |

## Setup 🎮

Send these on the bulk endpoint of interface 1, in order, and read the reply after each one. The header is `<cmd> 91 00 <subcmd> 00 <payload length> 00 00`. Bit 0 of the second reply byte means success.

| # | Purpose | Bytes |
|---|---|---|
| 1 | Firmware information | `10 91 00 01 00 00 00 00` |
| 2 | Select features | `0c 91 00 02 00 04 00 00` `27 00 00 00` |
| 3 | Enable buttons, sticks and rumble | `0c 91 00 04 00 04 00 00` `23 00 00 00` |
| 4 | Purpose unknown; the Linux driver notes that rumble is unreliable without it 📄 | `11 91 00 01 00 00 00 00` |
| 5 | Select the Pro input report | `03 91 00 0a 00 04 00 00` `09 00 00 00` |
| 6 | Start USB output | `03 91 00 0d 00 08 00 00` `01 00 ff ff ff ff ff ff` |

Before setup there are no input reports. Afterwards report `0x09` arrives every 4 ms.

**Use an allowlist.** The same endpoint also accepts commands that write or erase flash (`0x02`), update firmware (`0x0D`) and change Bluetooth pairing (`0x15`) 📄. A controller engine never needs them.

## Rumble report

64 bytes, written to interface 0:

```
[0x00]        02
[0x01]        0x50 | counter (0–F)      left side
[0x02..0x06]  left rumble, 5 bytes
[0x11]        0x50 | counter            right side
[0x12..0x16]  right rumble, 5 bytes
```

Each 5-byte block holds four 10-bit fields, lowest bits first:

```
value = hi_freq | hi_amp << 10 | lo_freq << 20 | lo_amp << 30     (5 bytes, little-endian)
```

- The low band and the left/right positions work as described 🎮.
- The unit of the frequency fields is unknown. SDL and Linux both use `0x187` for the high band and `0x112` for the low band 📄, and so did our tests.
- Each side has room for 15 bytes after the counter, so one report may be able to carry three consecutive blocks ❓.

## Timing 🎮

| | USB |
|---|---|
| Fastest update interval | 8 ms with blocking writes on Windows; faster writes just wait. The Linux driver uses 4 ms 📄 |
| Suggested interval | 8–12 ms |
| Latency, median (upper bound) | 48 ms |
| Keeps vibrating after the last packet | Less than 0.1 s (one test) |

Latency was measured with a Switch Pro Controller resting on top, so it also includes the contact between the two. Three of 30 pulses were not detected. It does not include HapticBus itself; see [the comparison](README.md#latency).

## What this means for a controller engine

**Keep resending.** Vibration stops almost at once when packets stop, unlike the first Switch Pro Controller, which keeps going for over a second.

## Safety

- The amplitude fields go up to 1023, but Linux caps them at 449 and SDL at 453, because higher values may damage the controller 📄. Treat that as a hard limit.
- We tested up to 120 only. The prototype limits the two bands of one side to 200 in total. That number is our own cautious choice, not a measured limit of the motors.

## Open questions

1. The high band. It was only tried at `0x187` and gave no clear reading. The sensor used cannot see high frequencies well, so this does not mean the motor was still ❓.
2. The unit of the frequency fields, and whether three blocks per report work.
3. Bluetooth.
4. How it feels in the hand, and how stable it is over long sessions.

## Sources

- [SDL `SDL_hidapi_switch2.c`](https://github.com/libsdl-org/SDL/blob/main/src/joystick/hidapi/SDL_hidapi_switch2.c)
- [Linux `hid-nintendo.c`](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-nintendo.c)
- [ndeadly/switch2_controller_research](https://github.com/ndeadly/switch2_controller_research)
