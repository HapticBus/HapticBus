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
| `outputs` | | Gains and optional band limits |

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
