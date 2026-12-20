# Mod format (schema v1)

A mod is one folder in [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods):

```
mods/<id>/
  mod.json      required — validated against schema/mod.schema.json
  README.md     optional — notes for players (known issues, recommended settings)
```

Mods are **pure data**. They never contain code, DLLs, or game assets (audio, textures, text).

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
| `routing` | ✅ | Which audio reaches the controller |
| `mapping` | Lv2+ ✅ | Which audio goes to which actuator |
| `outputs` | | Gains, and optional [analysis](#analysis) settings |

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

> The host app does not implement any `analysis` field yet. The format is defined first so that mods and tools can agree on it.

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

## Levels

| Level | Requirement |
|---|---|
| Lv1 | `routing` only |
| Lv2 | `routing` + at least one `mapping` entry |
| Lv3 | Lv2 + hand-tuned effects (asset format to be defined in schema v2) |

## Validation

Every pull request to hapticbus-mods is validated automatically. To check locally:

```
python scripts/validate.py
```
