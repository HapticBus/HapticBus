# HapticBus

**Feel the game, not the soundtrack.**

English | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

HapticBus is a community project that brings **audio-driven haptics to any controller, with music and dialogue kept out**.

> ⚠️ **Status: early development.** Nothing is usable yet. Star / watch the repo if you want to follow along, or jump in if you want to help build it.
>
> ⬇️ **Downloads:** HapticBus has not been released yet. Once it is, the only official downloads will be the [Releases of this GitHub organisation](https://github.com/HapticBus/HapticBus/releases). Downloads on any other site are not ours.

---

## The problem

Audio-to-haptics features (built into some controllers, or provided by third-party tools) listen to the game's **whole audio mix**. They can't tell an explosion from the soundtrack, so the controller buzzes along with the BGM and with every line of dialogue. AI filters help a little, but they always leak.

Native haptics only exist in the few games that were written for one specific controller, and even then the PC support is often poor.

## The idea

Games don't mix their audio into one blob until the very end. Inside the game's audio engine (Wwise, FMOD, Unreal, Unity…), **sound effects, music and voice live on separate buses**.

HapticBus taps the game's audio engine and sends **only the buses you want** to your controller:

```
Game audio engine
 ├─ Music bus ─────────┐
 ├─ Voice bus ─────────┼──► your speakers / headphones (unchanged)
 └─ SFX bus ───────────┘
        │
        └──► HapticBus ──► audio-to-haptics ──► controller
```

You still hear everything exactly as before. Your hands only feel what should be felt.

## How it fits together

| Part | What it does | Who maintains it |
|---|---|---|
| **Host app** | Installs and updates mods, recognises your controller and asks you to confirm it, shows guidance and warnings | Upstream + contributors |
| **Engine adapters** | Hook a family of games (XAudio2, FMOD, Wwise, CRI, Unity…) and take out the sounds that the mod lists | Contributors send source code, upstream compiles it |
| **Haptics engine** | The base that all controllers share: which sound gets which haptic features | Upstream + contributors |
| **Controller engines** | One per kind of controller: fine-tuning, the controller's own format, maximum strength | Upstream + contributors |
| **Game mods** | A few small **data files** per game: which sounds go to the controller. One mod serves all controllers | **Everyone** — see [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods) |
| **Mod Studio** (planned) | Shows every bus and event live while the game runs, lets you audition and feel them, exports a mod in one click | Upstream + contributors |

Every controller goes through the same parts. For the Flydigi Apex 6, the controller engine is simply empty: Flydigi's own engine makes the haptics, and HapticBus hands it the sounds.

Mods are **pure data**: no code, no DLLs. That makes them safe to review and easy to update when a game patches.

More detail: [docs/architecture.md](docs/architecture.md)

## Controllers (planned)

| Tier | Controllers | What you get |
|---|---|---|
| Voice-coil / HD haptics | Flydigi Apex 6 series, Sony DualSense / DualSense Edge | Full-detail haptics from the SFX audio |
| HD Rumble (linear resonant actuators) | Nintendo Switch Pro Controller, Nintendo Switch 2 Pro Controller | Frequency and strength follow the SFX audio |
| Rumble motors | Any XInput controller (Xbox and compatibles) | SFX-driven rumble — BGM and dialogue no longer shake your hands |

Want your controller supported? Open a [controller support request](../../issues/new/choose).

Controller support made by the community is marked **experimental** until at least two people have tested it on a real controller. See [the rules](CONTRIBUTING.md#controller-support-from-the-community).

## Audio engines

| State | Audio engines |
|---|---|
| Used in one game | XAudio2 2.9 |
| Built, only tested outside games so far | XAudio2 2.7 · FMOD Core · FMOD Ex · Wwise · CRI ADX2 · Unity's built-in audio · Serious Engine · SCREAM/NCA |
| Planned | Unreal Engine's own audio |

None of them has been released yet, and most support certain versions only: see [the full table](docs/mod-format.md#which-adapter-which-list). They need no mod loader such as BepInEx.

## Mod levels

Only Lv1 exists so far. Lv2 and Lv3 are planned.

| Level | What it does |
|---|---|
| **Lv1** | Keep music and voice out; everything else goes through generic audio-to-haptics |
| **Lv2** | Route specific buses/events to specific actuators (e.g. gunshots → right trigger) |
| **Lv3** | Hand-tuned haptic effects for specific events |

With Mod Studio, Lv1 will be quick to make, so most games can get one fast.

## Anti-cheat

HapticBus **will not inject into games protected by anti-cheat** while that anti-cheat is active. Online games with kernel anti-cheat are out of scope. See [docs/anticheat-policy.md](docs/anticheat-policy.md).

## Contributing

- Make a mod for a game you play → [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods)
- Work on the host app, adapters or controller support → [CONTRIBUTING.md](CONTRIBUTING.md)
- Plans → [ROADMAP.md](ROADMAP.md)

## Disclaimer

HapticBus is an independent, unofficial project. It is not affiliated with, endorsed by or sponsored by Flydigi, Sony Interactive Entertainment, Nintendo, Microsoft, Audiokinetic, Firelight Technologies, Epic Games, Unity Technologies, or any game publisher. All trademarks belong to their owners and are used only to describe compatibility.

Mods never contain game audio or other game assets.

## License

Host app and adapters: [GPL-3.0](LICENSE). Mods in [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods): CC0-1.0.
