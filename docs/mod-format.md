# Mod format (schema v1)

A mod is one folder in [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods):

```
mods/<id>/
  mod.json      required — validated against schema/mod.schema.json
  sounds.tsv    sound-list mods only — see below
  README.md     optional — notes for players (known issues, recommended settings)
```

Mods are **pure data**. They never contain code, DLLs, or game assets (audio, textures, or in-game text such as dialogue and descriptions). File names, hashes, lengths and categories of sounds are metadata, not assets.

## Minimal Lv1 example

Keep music and voice out, send everything else:

```json
{
  "$schema": "https://hapticbus.github.io/hapticbus-mods/schema/mod.schema.json",
  "schemaVersion": 1,
  "id": "example-game",
  "name": { "en": "Example Game", "zh-TW": "範例遊戲", "zh-CN": "示例游戏" },
  "version": "1.0.0",
  "level": 1,
  "authors": [{ "github": "your-github-name" }],
  "game": {
    "executables": ["ExampleGame.exe"],
    "stores": [{ "store": "steam", "appId": "000000" }],
    "antiCheat": { "type": "none" }
  },
  "engine": { "type": "wwise", "loader": "proxy-dll" },
  "routing": {
    "defaultAction": "include",
    "rules": [
      { "action": "exclude", "target": { "kind": "bus", "name": "Music*" } },
      { "action": "exclude", "target": { "kind": "bus", "name": "VO*" } }
    ]
  }
}
```

## Fields

| Field | Required | Meaning |
|---|---|---|
| `schemaVersion` | ✅ | Always `1` for now |
| `id` | ✅ | Lowercase slug; must equal the folder name |
| `name`, `description`, `notes` | `name` ✅ | Localized text; `en` is required, add `zh-TW`, `zh-CN`, `ja`… as you like |
| `version` | ✅ | Version of the **mod** (semver). Bump it on every change |
| `level` | ✅ | `1`, `2` or `3` (see below) |
| `authors` | ✅ | GitHub accounts of the people who made it |
| `game.executables` | ✅ | Process file names, e.g. `game.exe` (no folders) |
| `game.stores` | | Store IDs, used to show the right game card |
| `game.gameVersions` | | Versions you tested on; optional `exeSha256` lets the host warn on untested versions |
| `game.antiCheat` | ✅ | Anti-cheat type, and whether it can be launched without it. See [anticheat-policy.md](anticheat-policy.md) |
| `engine.type` | ✅ | `wwise`, `fmod`, `unreal`, `unity`, `other` |
| `engine.loader` | | `proxy-dll`, `ue4ss`, `bepinex`, `melonloader` |
| `engine.adapter` | | ID of an official adapter, for games that need a specific one. Only `xaudio2-soundlist` for now |
| `routing` | ✅, except in sound-list mods | Which audio reaches the controller |
| `sounds` | Sound-list mods ✅ | Replaces `routing`; see [Sound-list mods](#sound-list-mods) |
| `mapping` | Lv2+ ✅ | Which audio goes to which actuator |
| `outputs` | | Gains, and optional [analysis](#analysis) and [blend](#blend) settings |

## Routing

`rules` are checked **top to bottom; the first match wins**. Audio that matches no rule follows `defaultAction`.

Two common patterns:

- **Blocklist (most Lv1 mods):** `defaultAction: include`, then exclude music and voice.
- **Allowlist (games with messy mixes):** `defaultAction: exclude`, then include only the SFX buses.

### Targets

| `kind` | Engine | Notes |
|---|---|---|
| `bus` | Wwise, FMOD | Wwise bus name, or FMOD path such as `bus:/SFX` |
| `event` | Wwise, FMOD | Event name or path such as `event:/Weapons/Shot` |
| `submix` | Unreal | SoundSubmix object name |
| `soundClass` | Unreal | SoundClass object name |
| `mixerGroup` | Unity | AudioMixerGroup name |

Match by **`name`** (exact, or glob with `*` and `?`, case-sensitive) **or** by **`id`**, never both:

- Shipped Wwise games often strip names. Use the **ShortID** (32-bit integer) that Mod Studio shows.
- FMOD without a strings bank: use the **GUID** `{xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx}`.

## Sound-list mods

Some games have no bus or event names to filter by, for example games that use XAudio2 directly. Their mods list the sounds one by one instead.

> The host app has not been released yet, so this format cannot be used yet. The tool that makes the lists is not released either.

```json
"engine": { "type": "other", "loader": "proxy-dll", "adapter": "xaudio2-soundlist" },
"sounds": { "file": "sounds.tsv" }
```

- With the `xaudio2-soundlist` adapter, `sounds` is required and `routing` is not allowed. In every other mod it is the other way round.
- `sounds.file` is always `sounds.tsv`.
- `sounds.send` is optional. It lists the [categories](#categories) that reach the controller, at least one and none twice, for example `"send": ["sfx", "vocal", "ui"]`.
- **Without `send`, only `sfx` and `vocal` are sent.** Interface sounds, ambience and everything in `other` stay out. To keep out only music and speech, list every category except `music` and `voice`.
- These mods must be `level: 1` for now, because a `mapping` target cannot name a category yet.

### sounds.tsv

UTF-8 without BOM, columns separated by tabs, at least one sound, 5 MB at most. The first line is always the header:

```
bytes	hash	category	name
48000	00000000000000a1	sfx	example_hit
12000	00000000000000b1	vocal	example_roar
```

| Column | Rule |
|---|---|
| `bytes` | Size of the sound data in bytes, from 1 to 4294967295 |
| `hash` | Fingerprint of the start of the sound: 16 lowercase hexadecimal characters. `cbf29ce484222325` is not allowed; it means that no fingerprint could be made because the sound starts with silence |
| `category` | One of the [categories](#categories) below |
| `name` | The game's internal file name, 1 to 128 characters, no control characters. Only for people to read; not used for matching |

- A sound is recognised by `bytes` **and** `hash` together, so that pair must be unique. Different sounds can share a hash.
- Sounds that are not in the list are never sent, so music and voice do not have to be listed.
- The validator warns when `send` includes `music` or `voice`, or a category that no sound in the list has. Without `send`, it warns only when the list has neither `sfx` nor `vocal`, because nothing would be sent.

### Categories

| Category | For | Sent without `send` |
|---|---|---|
| `sfx` | Sound effects, such as hits and explosions | Yes |
| `vocal` | Voices without speech, such as shouts, screams and the roar of a boss | Yes |
| `voice` | Speech, such as dialogue and narration | No |
| `music` | Music | No |
| `ambience` | Background sounds, such as wind and rain | No |
| `ui` | Menus and other interface sounds | No |
| `other` | Everything that fits nowhere else | No |
| `footstep` | Footsteps | No |

`vocal` and `voice` are separate so that a roar can be felt while speech stays out. A line of dialogue or the name of an attack is `voice`, even when it is shouted.

## Mapping (Lv2+)

Abstract actuators: `gripLeft`, `gripRight`, `triggerLeft`, `triggerRight`. Gains go from `0` to `4` (1 = unchanged).

```json
"mapping": [
  { "target": { "kind": "event", "name": "Play_Gun_Fire*" }, "outputs": { "triggerRight": 1.2, "gripRight": 0.4 } },
  { "target": { "kind": "bus", "name": "Footsteps" }, "outputs": { "gripLeft": 0.3, "gripRight": 0.3 } }
],
"outputs": { "default": { "gripLeft": 1, "gripRight": 1 } }
```

Each output backend maps actuators onto its hardware. On XInput pads, for example, grips become the low/high-frequency motors and triggers become impulse triggers where available, or fold into the grips.

On controllers without trigger actuators (e.g. Nintendo Switch Pro Controller and Switch 2 Pro Controller), trigger output is folded into the grip on the same side: `triggerLeft` into `gripLeft`, `triggerRight` into `gripRight`.

## Analysis

`outputs.analysis` tunes how sound is turned into haptics. Everything is optional; leave it out and the defaults are used.

> These settings cannot be used yet. A first version of the [haptics engine](haptics-engine.md) reads them, but the host app has not been released and the engine does not drive a controller yet. Settings in a `mapping` entry have no effect in that version.

| Field | Range | Default | Meaning |
|---|---|---|---|
| `envelope.attackMs` | 1–50 | 5 | How fast the strength rises |
| `envelope.releaseMs` | 10–500 | 80 | How fast it falls |
| `gate.thresholdDb` | -80–0 | -50 | Anything quieter gives no haptics; keeps ambient noise out |
| `compressor.thresholdDb` | -60–0 | -24 | Level above which loud sounds are evened out |
| `compressor.ratio` | 1–20 | 3 | How strongly they are evened out |
| `curve.gamma` | 0.3–3 | 1 | Strength curve; 1 is linear |
| `frequency.analysisBandHz` | `[min, max]`, 20–20000 | `[20, 8000]` | Audio frequencies that are analysed |
| `frequency.crossoverHz` | 40–400 | 120 | Split between the low and high bands |
| `frequency.tactileRangeHz` | `[min, max]`, 20–1000 | `[40, 320]` | Vibration frequencies to aim for |
| `emphasis.enabled` | `true` / `false` | `true` | Add a short pulse on sudden sounds such as gunshots |
| `emphasis.sensitivity` | 0–1 | 0.5 | How easily a pulse is triggered |
| `emphasis.strength` | 0–2 | 1 | How strong the pulse is |
| `emphasis.minIntervalMs` | 10–500 | 40 | Shortest time between two pulses |

In every `[min, max]` pair, `min` must be lower than `max`. If `crossoverHz` lies outside `analysisBandHz`, only one of the two bands carries any signal. That is allowed, for example to use high frequencies only, but the validator warns about it in case it was not intended.

A `mapping` entry can carry its own `analysis`. Write **only the fields you want to change**; the rest keep the values from `outputs.analysis`. A `[min, max]` pair is replaced as a whole.

```json
"mapping": [
  {
    "target": { "kind": "bus", "name": "Weapons" },
    "outputs": { "triggerRight": 1.2 },
    "analysis": { "emphasis": { "strength": 1.5 } }
  }
],
"outputs": {
  "analysis": {
    "gate": { "thresholdDb": -45 },
    "frequency": { "analysisBandHz": [30, 6000] }
  }
}
```

Here `Weapons` uses a stronger pulse and still gets the -45 dB gate and the 30–6000 Hz band.

## Blend

Many games already make the controller rumble. HapticBus is meant to **add** haptics from sound effects on top of that rumble, not to replace it. `outputs.blend` sets how the two are combined. Everything is optional.

> These settings cannot be used yet. HapticBus does not read or pass on a game's own rumble so far; only the format is defined.

| Field | Range | Default | Meaning |
|---|---|---|---|
| `mode` | `mix`, `max`, `nativeOnly`, `audioOnly` | `mix` | `mix` adds both, `max` uses the stronger one. `nativeOnly` and `audioOnly` use just one of them and are meant for comparing and debugging |
| `nativeGain` | 0–4 | 1 | Strength of the game's own rumble |
| `audioGain` | 0–4 | 1 | Strength of the haptics made from sound effects |
| `duckDb` | 0–24 | 6 | How far the haptics made from sound effects are lowered while the game's own rumble is at full strength, so that the two do not blur |

- In `mix`, only the haptics made from sound effects give way; the game's own rumble is not turned down to make room for them. See [how the two are combined](haptics-engine.md#together-with-the-games-own-rumble).
- The validator warns about `audioOnly` and `nativeGain: 0`, because the game's own rumble would be lost, and about `nativeOnly`, because the mod's sound effects would do nothing.
- Sound-list mods can use `outputs.blend` too.

```json
"outputs": {
  "blend": { "audioGain": 0.8, "duckDb": 9 }
}
```

This suits a game whose own rumble is already good: the sound effects are a little weaker, and step back further while the game rumbles.

## Levels

| Level | Requirement |
|---|---|
| Lv1 | `routing` only, or `sounds` in a sound-list mod |
| Lv2 | `routing` + at least one `mapping` entry |
| Lv3 | Lv2 + hand-tuned effects (asset format to be defined in schema v2) |

## Validation

Every pull request to hapticbus-mods is validated automatically. To check locally:

```
python scripts/validate.py
```
