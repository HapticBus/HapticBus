# Controller protocol notes

| Controller | Notes |
|---|---|
| Flydigi Apex 6 / 6 Pro | [flydigi-apex6.md](flydigi-apex6.md) |
| Nintendo Switch Pro Controller | [nintendo-switch-pro.md](nintendo-switch-pro.md) |
| Nintendo Switch 2 Pro Controller | [nintendo-switch2-pro.md](nintendo-switch2-pro.md) |

## Latency

How long after a sound do you feel it? Two parts add up:

- **HapticBus:** from the game making a sound to the report being sent to the controller. Our target is under 20 ms. This is a goal, not a measurement.
- **Controller:** from sending the report to the vibration showing up in a motion sensor. This part was measured, on one controller of each kind. Software cannot shorten it.

| Controller | Connection | Controller, measured median | Total, **estimate** |
|---|---|---|---|
| Nintendo Switch Pro Controller | USB | 60 ms | about 80 ms |
| Nintendo Switch Pro Controller | Bluetooth | 44 ms | about 65 ms |
| Nintendo Switch 2 Pro Controller | USB | 48 ms | about 70 ms |
| Nintendo Switch 2 Pro Controller | Bluetooth | Not measured yet | — |
| Flydigi Apex 6 / 6 Pro | Any | Not measured yet | — |

- **Nobody has measured the total yet.** The last column is the measured median plus our 20 ms target, rounded. It only holds if that target is met.
- The measured values include the sensor and the trip back to the PC, so the motor really starts earlier. They are medians: single pulses can take longer. Over USB, 95 % of the Switch Pro pulses were detected within 88 ms.
- On the Apex 6, the vendor's engine turns the sound into haptics and adds its own delay, so the 20 ms target does not cover the whole PC side there.
