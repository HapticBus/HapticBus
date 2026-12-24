# Architecture

HapticBus has four parts. They are the same for every controller:

| Part | What it does |
|---|---|
| **Host app** | Installs mods, recognises the controller and asks the player to confirm it, shows guidance and warnings |
| **Engine adapters** | Inside the game: take out the sounds that the mod lists. One per audio engine |
| **Haptics engine** | The base that all controllers share: which sound gets which haptic features |
| **Controller engines** | One per kind of controller: fine-tune what comes from the base, turn it into the controller's own format, and keep it below the maximum strength |

A [mod](mod-format.md) is data only: a list of the sounds that vibrate. The same mod serves all controllers.

```
┌──────────────────────── game process ─────────────────────────┐
│  audio engine (Wwise / FMOD / Unreal / Unity / …)             │
│     buses ──► normal output ──► speakers / headphones         │
│       │                                                       │
│       └─ engine adapter: takes only the sounds the mod lists  │
└──────────────┼────────────────────────────────────────────────┘
               │ shared-memory ring buffer
┌──────────────▼───────── HapticBus program ────────────────────┐
│  host app ── mods, controller check, guidance and warnings    │
│                                                               │
│  haptics engine ── audio → haptic features (shared base)      │
│       │                                                       │
│  controller engine ── one per kind of controller:             │
│       fine-tuning, the controller's format, maximum strength  │
└───────┼───────────────────────────────────────────────────────┘
        ▼
   controller
```

## What exists so far

Nothing has been released yet. This is what works in our own builds:

| Controller | Controller engine |
|---|---|
| Nintendo Switch Pro Controller | First version, used in one game over USB |
| Flydigi Apex 6 series | [Empty](#flydigi-apex-6-an-empty-controller-engine): Flydigi's own engine makes the haptics. Used in one game, on an Apex 6 Pro |
| Sony DualSense, XInput controllers, Nintendo Switch 2 Pro Controller | Planned |

Sound effects can also be added to the game's own rumble; see [what has been tried](haptics-engine.md#together-with-the-games-own-rumble). The state of each adapter is in the table below.

## Components

### Engine adapters

One adapter per audio engine family. Mods never ship code: the adapters come from this project, and only upstream compiles them.

| Audio engine | How the adapter takes out the sounds | State |
|---|---|---|
| XAudio2 2.9 | Recognises each listed sound by its data and mixes a copy | Used in one game |
| XAudio2 2.7 | The same | Built |
| FMOD Core, FMOD Ex | Recognises each listed sound and copies it on its channel, with a DSP of its own | Built |
| Wwise | Adds an effect to the listed buses that only makes a copy | Built |
| CRI ADX2 | In Unity games: copies the listed buses. Where CRI is part of the game's program: copies the listed cues | Built |
| Unity's built-in audio | Recognises each listed sound by its name and copies it on its way to the mixer | Built |
| Serious Engine, SCREAM/NCA | Mixes the listed sounds a second time inside the game's own mixer. Known builds only | Built |
| Unreal Engine's own audio | Listens to the listed submixes | Planned |

*Built* means finished, but only tested outside games so far. Which versions are supported, and which list each adapter reads, is in the [mod format](mod-format.md#which-adapter-which-list).

Every finished adapter is a **proxy DLL**: one file next to the game's program, with the name of a system library that the game loads. It passes the game's calls on to the real library. It does not replace or change any file of the game, and it needs no mod loader such as BepInEx. Deleting the file removes the adapter.

Each adapter:

- applies the mod's [list](mod-format.md#which-adapter-which-list) and writes the audio into the ring buffer, split by sound category. It knows nothing about the controller;
- never changes what the player hears;
- will also show a live list of buses and events with levels, for Mod Studio (planned).

### Ring buffer

Lock-free single-producer / single-consumer shared memory, fixed sample rate (target 48 kHz float). It carries one stereo set per sound category: up to 8 sets, each tagged with the category ID from the mod. Which motor a set ends up on is decided entirely by the controller engine.

> This is the design we are working towards. The current prototype sends a single stereo mix of all sound effects.

Latency target: **under 20 ms** of processing, from the adapter writing a sound to the controller engine sending it to the controller. The controller adds its own delay, which software cannot remove: the measured medians, themselves upper bounds, are 44–60 ms on a Switch Pro Controller and 48 ms on a Switch 2 Pro Controller. See [latency by controller](protocols/README.md#latency).

### Host app

- **Mods:** installs and removes them, matches the running game by executable name, enforces the [anti-cheat policy](anticheat-policy.md). Downloading them from the mod index is planned.
- **Controller check:** recognises the controller from what Windows knows about it, and asks the player to confirm it before HapticBus sends it any vibration. A format or strength that is meant for another controller may damage it, so when in doubt, nothing is sent.
- **Guidance and warnings:** what to do next, and what is wrong if nothing vibrates.

### Haptics engine

The base that all controllers share ([how it works](haptics-engine.md)). It turns the sounds into haptic features: the strength and frequency of a low and a high band, and a pulse on sudden sounds. It knows nothing about the controller, so an improvement here reaches every controller whose engine builds on it.

### Controller engines

One per kind of controller, built on the haptics engine. Each one

- fine-tunes the features for its hardware, for example by moving them to frequencies where the controller responds well;
- turns them into the format that the controller understands:
  - **Waveform** (voice coils, planned): close to the audio waveform itself, band-limited and compressed.
  - **Parametric** (HD Rumble linear resonant actuators): frequency and strength, at the rate the controller can accept.
  - **Envelope** (rumble motors, planned): strength only;
- caps the maximum strength as the very last step, because some actuators can be damaged when driven at full power. No setting of a mod or a player can raise that cap.

#### Flydigi Apex 6: an empty controller engine

The Apex 6 follows the same architecture. Its controller engine is empty, because Flydigi's own engine already makes the haptics: HapticBus only hands it the sounds that the mod lists.

- Flydigi's engine gets the sounds as they are, before the haptics engine. Changes to the shared base therefore make no difference on this controller.
- Strength and feel are set in Flydigi's own app.
- HapticBus sends no vibration to the controller itself, so it does not compete with Flydigi's software for it.

See [protocols/flydigi-apex6.md](protocols/flydigi-apex6.md).

### Mod Studio

Planned. Runs with the game. Shows every bus/event live with level meters, lets the author mute, solo, audition and feel each one on the controller, then exports a valid mod. This is what lets non-programmers make mods.

## What you can contribute

Pull requests are welcome for every part, with two limits:

| Part | Pull requests |
|---|---|
| Host app, haptics engine, controller engines, tools for making mods | Welcome |
| Mods | Welcome, in [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods) |
| Engine adapters | Source code only. They run inside games, so upstream compiles them; compiled files are not accepted |

**A pull request that tunes the feel cannot change the maximum strength** of a controller engine. Support for a new controller is marked experimental until two people have tested it on a real one; see [the rules](../CONTRIBUTING.md#controller-support-from-the-community).

The source code has not been published yet. See [CONTRIBUTING.md](../CONTRIBUTING.md).

## Open questions

- Whether a game with no hookable engine should fall back to real-time source separation (speech / music / effects) on the process's audio, at higher latency.
- Lv3 effect asset format (schema v2).
