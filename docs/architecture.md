# Architecture

```
┌──────────────────────── game process ────────────────────────┐
│  audio engine (Wwise / FMOD / Unreal / Unity)                 │
│     buses ──► normal output ──► speakers / headphones         │
│       │                                                       │
│       └─ engine adapter: taps only the routed buses/events    │
│              │  (plus a live list of all buses/events,        │
│              │   used by Mod Studio)                          │
└──────────────┼────────────────────────────────────────────────┘
               │ shared-memory ring buffer (one stereo set per sound category)
┌──────────────▼──────────── host app ──────────────────────────┐
│  mod manager ── picks the mod for the running game            │
│  haptics engine ── audio → haptic signal (per actuator)       │
│  output backend ── Flydigi Apex 6 / DualSense / XInput / …    │
│  coexistence ── takes or yields control of the controller     │
└───────────────────────────────────────────────────────────────┘
```

## Components

### Engine adapters

One adapter per audio engine family, shipped and signed by upstream. Mods never ship code.

| Engine | Approach | Loader |
|---|---|---|
| Wwise | Hook the sound engine; tap the output of selected busses / events | proxy DLL |
| FMOD | Attach a capture DSP to the channel group of selected buses | proxy DLL |
| Unreal | Register a submix buffer listener on selected submixes | UE4SS |
| Unity | Tap selected AudioMixer groups | BepInEx / MelonLoader |

Each adapter:

- applies the mod's `routing` (or `sounds` list) and writes the audio into the ring buffer, split by sound category. It knows nothing about the controller;
- exposes a live list of buses and events with levels, for Mod Studio;
- never changes what the player hears.

### Ring buffer

Lock-free single-producer / single-consumer shared memory, fixed sample rate (target 48 kHz float). It carries one stereo set per sound category: up to 8 sets, each tagged with the category ID from the mod. Which motor a set ends up on is decided entirely by the host app, which applies the mod's `mapping` to the controller in use.

> This is the design we are working towards. The current prototype sends a single stereo mix of all sound effects.

Latency target: **under 20 ms** of processing, from the adapter writing a sound to the host sending it to the controller. The controller adds its own delay, which software cannot remove: the measured medians, themselves upper bounds, are 44–60 ms on a Switch Pro Controller and 48 ms on a Switch 2 Pro Controller. See [latency by controller](protocols/README.md#latency).

### Host app

- **Mod manager:** downloads the mod index, matches the running game by executable name (and hash when present), enforces the [anti-cheat policy](anticheat-policy.md).
- **Haptics engine** ([how it works](haptics-engine.md)): turns audio into haptic signals, in one of three ways depending on the hardware:
  - **Waveform** (voice coils): close to the audio waveform itself, band-limited and compressed.
  - **Parametric** (HD Rumble linear resonant actuators): extracts frequency and amplitude from the audio and sends them at the rate the controller can accept.
  - **Envelope** (rumble motors): strength only.

  Every output backend must cap the maximum strength, because some actuators can be damaged when driven at full power.
- **Output backends:** one per controller family. Each declares its actuators and capabilities.
- **Coexistence:** must play nicely with vendor software. For Flydigi controllers this means using the firmware's third-party takeover and the vendor engine's ownership lease rather than fighting over the device. On the Apex 6 Pro there is another option, confirmed to work: feed SFX-only audio to the vendor engine and let it do the audio-to-haptics step; strength is then set in the vendor's app. This shortcut is specific to Flydigi. On every other controller, audio-to-haptics and strength tuning are the host app's job. See [protocols/flydigi-apex6.md](protocols/flydigi-apex6.md).

### Mod Studio

Runs with the game. Shows every bus/event live with level meters, lets the author mute, solo, audition and feel each one on the controller, then exports a valid `mod.json`. This is what lets non-programmers make mods.

## Open questions

- The game's own rumble: haptics from sound effects should be added on top of it, and a mod can choose how ([`outputs.blend`](mod-format.md#blend)). Not implemented yet. How to get at that rumble without another tool writing to the same controller is still open.
- Whether a game with no hookable engine should fall back to real-time source separation (speech / music / effects) on the process's audio, at higher latency.
- Lv3 effect asset format (schema v2).
