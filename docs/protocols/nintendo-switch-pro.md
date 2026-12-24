# Nintendo Switch Pro Controller — HD Rumble notes

The encoding and setup come from community documentation and open-source drivers (see [Sources](#sources)). The measurements were made on **one controller**, mostly at low strength, on Windows 11.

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

### Two or three steps in one packet

The four bytes of a side can also carry two or three steps instead of one, which allows much shorter hits than one step per packet. Read them as a little-endian 32-bit number; the top two bits select the layout 📄:

| Top two bits | Content |
|---|---|
| 0 | No new data |
| 1 | One step (the format above), or three steps of which the first has a single 7-bit value |
| 2 | Two steps |
| 3 | Three steps, all made of 5-bit codes |

- Packets with three 5-bit steps make the controller vibrate over Bluetooth 🎮. USB is untested.
- Each step probably lasts about 5 ms ❓. We have not measured this.
- A 5-bit code that sets an amplitude keeps the frequency of the step before it. Code 0 silences the band and resets it to 160 Hz (low) or 320 Hz (high) 📄. So after a one-step packet with another frequency, three-step packets should keep that frequency until a code 0 arrives; we have not confirmed this ❓. With one more one-step packet at 160 and 320 Hz in between, the change to three steps felt smooth to one tester, at low strength over Bluetooth 🎮.
- Some codes change the previous value instead of setting one. Avoid them: after a lost packet, the controller and the host no longer agree on the strength.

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

## What this means for a controller engine

- **Always send silence explicitly.** If the host stops or crashes, the controller keeps vibrating for more than a second.
- **Move low sounds up, and compensate the strength.** Much of an explosion's energy sits at 35–105 Hz, where the controller hardly responds, so sending it at its original frequency is barely detectable 🎮. Limiting the frequency range is not enough: the same amplitude differs several times in strength between 120 and 165 Hz.

## Safety

- Step 100 (amplitude 1.0) is the documented safe maximum per band 📄. Values above it fit in the report but can damage the actuators.
- In the three-step layout, 5-bit code 1 means amplitude 1.0 📄. Decode every step and check it before sending.
- The sources give this maximum for one band. They do not say whether both bands may reach it at the same time, but SDL sends both at 1.0 when a game asks for full strength 📄.
- The host app uses the same limit: 1.0 per band, for the game's own rumble, for sound effects, and for both added up.

Our own tests have had both bands at 1.0 only in a few short pulses:

| Length | Strongest we have sent, both bands of one side in total 🎮 |
|---|---|
| Up to 0.3 seconds | 2.0; five pulses over Bluetooth, without a disconnect, noise or noticeable heat |
| Longer | 0.3 |

With both bands at 150 Hz and the controller on a table, the shaking grows with the strength up to a total of about 1.0, and hardly at all above 1.4 🎮. Steam, sending a game's own rumble at its strongest setting, shook the controller slightly more than our 1.7, also at about 150 Hz 🎮. So its total could be anything from about 1.4 up to 2.0 ❓.

The effect of long use on the motors has not been tested.

## Open questions

1. The useful range of the high band. With the sensor, it was only tried alone at 450 and 640 Hz, with a faint reading over USB and almost none over Bluetooth. The sensor samples every 5 ms and cannot see high frequencies well, so this does not mean the motor was still ❓. One tester could feel 250, 320 and 400 Hz at amplitude 0.3 over Bluetooth 🎮.
2. Strong vibration for longer than 0.3 seconds, and stability over long sessions.
3. The three-step layout: USB, the real length of a step, and whether it keeps the frequency of the packet before.

## Sources

- [dekuNukem/Nintendo_Switch_Reverse_Engineering](https://github.com/dekuNukem/Nintendo_Switch_Reverse_Engineering)
- [SDL `SDL_hidapi_switch.c`](https://github.com/libsdl-org/SDL/blob/main/src/joystick/hidapi/SDL_hidapi_switch.c)
- [switchbrew: Joy-Con](https://switchbrew.org/wiki/Joy-Con) (layouts with two or three steps)
- [MissionControl `switch_hd_rumble_decoder.cpp`](https://github.com/ndeadly/MissionControl/blob/master/mc_mitm/source/controllers/switch_hd_rumble_decoder.cpp) (meaning of the 5-bit codes). GPL-2.0 only, so its code cannot be copied into HapticBus, which is GPL-3.0
- [Linux `hid-nintendo.c`](https://github.com/torvalds/linux/blob/master/drivers/hid/hid-nintendo.c)
