# Nintendo Switch Pro Controller — HD Rumble notes

The encoding and setup come from community documentation and open-source drivers (see [Sources](#sources)). The measurements were made on **one controller** at low strength, on Windows 11.

🎮 = confirmed on hardware · 📄 = from the sources, not measured by us · ❓ = inferred

## Device

| | |
|---|---|
| VID / PID | `057E:2009` 🎮 |
| Connection | USB and Bluetooth, both plain HID 🎮 |
| Output report size | 64 bytes over USB, 49 over Bluetooth 🎮 |

**Do not identify the controller by VID/PID alone.** A Flydigi Apex 6 Pro was seen showing up briefly as `057E:2009` during a firmware update 🎮.

## Setup 🎮

1. USB only: send `80 02`, `80 03`, `80 02`, `80 04`. The first three are answered with an `81 xx` report; `80 04` is not. Send `80 05` when done, so the controller returns to its normal timeout behaviour.
2. Both connections: send subcommand `48 01` to enable vibration.

## Rumble report 🎮

```
10 <counter 0–F> <left: 4 bytes> <right: 4 bytes>
```

Pad with zeros to the report size. Each side carries a high band (82–1253 Hz) and a low band (41–626 Hz), each with its own amplitude.

```
code = round(log2(hz / 10) * 32)
hf   = (code - 0x60) * 4
lf   = code - 0x40

i      = amplitude step, 0–100
hf_amp = 2 * i
lf_amp = 0x40 + i // 2            plus 0x8000 when i is odd

byte 0 = hf & 0xFF
byte 1 = hf_amp | ((hf >> 8) & 1)
byte 2 = lf | ((lf_amp >> 8) & 0x80)
byte 3 = lf_amp & 0xFF
```

Silence is `00 01 40 40`. Amplitude for each step (within 0.3 % of the published tables):

| Step | Amplitude |
|---|---|
| 0 | 0 |
| 1 | 0.0078 |
| 2–15 | 2^(i/4) / 119.6 |
| 16–31 | 2^(i/16) / 17 |
| 32–100 | 2^(i/32) / 8.7 |

## Timing 🎮

Measured with the controller's own motion sensor.

| | USB | Bluetooth |
|---|---|---|
| Fastest useful update interval | 16 ms; faster writes just wait | 10 ms; at 8 ms and below packets queue up and latency rises to 75–90 ms |
| Suggested interval | 16–20 ms | 15–20 ms; SDL uses a conservative 30 ms 📄 |
| Latency, median (upper bound) | 60 ms | 44 ms |
| Keeps vibrating after the last packet | 1.2–1.4 s | 1.2 s |

- Latency runs from sending the report to seeing the vibration in the sensor data. It includes the sensor and the trip back, so the motor starts earlier than this. It does not include HapticBus itself; see [the comparison](README.md#latency).
- Each Bluetooth interval was tested for 6 seconds. Long sessions are untested.
- At intervals of 20 ms and below, some single-packet pulses were not detected. A short pulse should span at least two packets.

## Low-band frequency response 🎮

Amplitude 0.3 over USB, strongest reading = 100 %. One 0.3-second reading per frequency:

| Hz | 60 | 80 | 110 | 120 | 130 | 140 | 150 | 155 | 160 | 165 | 170 | 180 | 190 | 220 | 320 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Relative strength | 2 % | 6 % | 17 % | 28 % | 33 % | 44 % | 59 % | 74 % | 98 % | 100 % | 63 % | 57 % | 52 % | 19 % | 15 % |

The response is a narrow peak at 160–165 Hz. It stays above half strength from roughly 145 to 190 Hz, and drops to about a quarter at 120 Hz. Fewer points were measured over Bluetooth; they also peak at 160 Hz. The sensor reads too low around 200 Hz.

## What this means for a backend

- **Always send silence explicitly.** If the host stops or crashes, the controller keeps vibrating for more than a second.
- **Move low sounds up, and compensate the strength.** Much of an explosion's energy sits at 35–105 Hz, where the controller hardly responds, so sending it at its original frequency is barely detectable 🎮. Limiting the frequency range is not enough: the same amplitude differs several times in strength between 120 and 165 Hz.

## Safety

- Step 100 (amplitude 1.0) is the documented safe maximum per band 📄. Values above it fit in the report but can damage the actuators.
- We tested up to 0.3 only. The prototype limits the two bands of one side to 0.5 in total. That number is our own cautious choice, not a measured limit of the motors.

## Open questions

1. The useful range of the high band. It was only tried alone at 450 and 640 Hz, with a faint reading over USB and almost none over Bluetooth. The sensor samples every 5 ms and cannot see high frequencies well, so this does not mean the motor was still ❓.
2. How it feels in the hand, and how stable it is over long sessions.

## Sources

- [dekuNukem/Nintendo_Switch_Reverse_Engineering](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering)
- [SDL `SDL_hidapi_switch.c`](https://github.com/libsdl-org/SDL/blob/main/src/joystick/hidapi/SDL_hidapi_switch.c)
- [Linux `hid-nintendo.c`](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-nintendo.c)
