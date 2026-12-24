# Mod format (schema v1)

A mod is one folder in [hapticbus-mods](https://github.com/HapticBus/hapticbus-mods):

```
mods/<id>/
  mod.json      required — validated against schema/mod.schema.json
  sounds.tsv    ┐
  routing.tsv   ├ one of these; the adapter decides which
  clips.tsv     ┘
  README.md     optional — notes for players (known issues, recommended settings)
```

`mod.json` says which game the mod is for. The list says which sounds are sound effects. There is one rule: **whatever is in the list vibrates, and nothing else.** Music and speech stay out simply by not being listed.

One mod serves all controllers, so nothing in it is about a controller.

Mods are **pure data**. They never contain code, DLLs, or game assets (audio, textures, or in-game text such as dialogue and descriptions). File names, hashes, lengths and categories of sounds are metadata, not assets.

> The host app and the tool that makes the lists have not been released yet, so mods cannot be used yet.

## Example

`mod.json`:

```json
{
  "$schema": "https://hapticbus.github.io/hapticbus-mods/schema/mod.schema.json",
  "schemaVersion": 1,
  "id": "example-quest",
  "name": { "en": "Example Quest", "zh-TW": "範例任務", "zh-CN": "示例任务" },
  "version": "1.0.0",
  "authors": [{ "github": "your-github-name" }],
  "game": {
    "executables": ["ExampleQuest.exe"],
    "stores": [{ "store": "steam", "appId": "000000" }],
    "antiCheat": { "type": "none" }
  },
  "engine": { "adapter": "xaudio2-soundlist" }
}
```

`sounds.tsv`, with tabs between the columns:

```
# hapticbus xaudio2-soundlist 1
bytes	hash	category	name
48000	00000000000000a1	sfx	example_hit
12000	00000000000000b1	vocal	example_roar
```

There is a complete example for every kind of list in [`mods/_examples`](https://github.com/HapticBus/hapticbus-mods/tree/main/mods/_examples).

## Fields

| Field | Required | Meaning |
|---|---|---|
| `schemaVersion` | ✅ | Always `1` for now |
| `minAppVersion` | | The oldest HapticBus that can use this mod, like `1.2.0`. Write it if the mod uses an adapter, a category or a kind of line that came later. An older HapticBus then asks the player to update |
| `id` | ✅ | Small letters, digits and `-`, at most 64 characters; must equal the folder name |
| `name`, `description`, `notes` | `name` ✅ | Localized text; `en` is required, add `zh-TW`, `zh-CN`, `ja`… as you like |
| `version` | ✅ | Version of the **mod** (semver). Bump it on every change |
| `authors` | ✅ | GitHub accounts of the people who made it |
| `game.executables` | ✅ | Process file names, e.g. `game.exe` (no folders). One to eight, all in the same folder |
| `game.executableFolder` | | Where they lie below the game's install folder, e.g. `bin/x64`. Only needed if the game brings another file with the same name somewhere else, such as an older version of itself |
| `game.nativeControllers` | | `switchPro` and `dualSense`: `true` if the game reads this controller by itself, without Steam, `false` if it does not. **Leave out what you have not checked.** HapticBus hands its own controller to the game only where this says `false`, because a second one would press every button twice. `dualSense` has no effect yet |
| `game.stores` | | Store IDs, used to find the game and to show the right game card. Each store once |
| `game.gameVersions` | | Versions you tested on. Write the **file version** of the executable: right-click it, Properties, Details. The version in the game's menu is often another one, and players would then be told that their version is untested |
| `game.antiCheat` | ✅ | What the game uses. For now, only mods with `{ "type": "none" }` are accepted. See [anticheat-policy.md](anticheat-policy.md) |
| `engine.adapter` | ✅ | ID of an official adapter; see [Which adapter, which list](#which-adapter-which-list) |
| `engine.dllName` | | The name that the adapter's DLL gets next to the game. Only for `xaudio2-27-soundlist`: `XAudio2_7.dll` (the default), `X3DAudio1_7.dll` or `version.dll` |
| `engine.version` | | Version of the audio engine; only a note |
| `outputs` | | Optional [blend](#blend) and [analysis](#analysis) settings |

`mod.json` may be 64 KB at most. HapticBus skips fields that it does not know, so that it can read newer mods. **It does not tell you about a misspelled field; the [validator](#validation) does.**

## Which adapter, which list

Every audio engine knows its sounds by something else, so there are several kinds of list. The end of the adapter's ID says which file you need:

| `engine.adapter` | For games that use | File | A sound is recognised by | Tested in a game |
|---|---|---|---|---|
| `xaudio2-soundlist` | XAudio2 2.9 | [`sounds.tsv`](#sound-lists) | `bytes` and `hash` | Yes, one |
| `xaudio2-27-soundlist` | XAudio2 2.7, 64-bit games | [`sounds.tsv`](#sound-lists) | `bytes` and `hash` | Not yet |
| `fmod-soundlist` | FMOD Core 1.10, 64-bit games | [`sounds.tsv`](#sound-lists) | `hash` | Not yet |
| `fmodex-soundlist` | FMOD Ex 4.44, 32-bit games | [`sounds.tsv`](#sound-lists) | `hash` | Not yet |
| `serious-soundlist` | Serious Engine, known builds only | [`sounds.tsv`](#sound-lists) | `hash` | Not yet |
| `cri-cuelist` | CRI Atom built into the game's program, known builds only | [`sounds.tsv`, other columns](#cue-lists) | cue sheet and cue | Not yet |
| `cri-routing` | CRI ADX2 in a Unity game | [`routing.tsv`](#cri-routing) | the mixer bus it plays on | Not yet |
| `wwise-routing` | Wwise 2016.2 whose functions the game's program exports | [`routing.tsv`](#wwise-routing) | the mixer bus it plays on | Not yet |
| `scream-nca-routing` | SCREAM/NCA, known builds only | [`routing.tsv`](#scream-nca-routing) | the game's own groups | Not yet |
| `unity-clips` | Unity's built-in audio | [`clips.tsv`](#clip-lists) | its name | Not yet |

**Known builds only** means that the adapter has to be extended for each new game before a mod can work. Ask first by opening a [game request](https://github.com/HapticBus/hapticbus-mods/issues/new/choose).

Adapters that are marked "Not yet" have only been tested outside games. Their rules may still change after the first real test.

### What you fill in, and what the tool does

You can fill in `mod.json` yourself: the name of the game, its program, its store ID, and your GitHub name. The lists are not meant to be written by hand: hashes, cue numbers and bus numbers come from the tool that makes the lists. What you can do in a list is correct a category, or delete a line for a sound that should not vibrate.

## Rules for every list

- UTF-8 without BOM, columns separated by tabs.
- **The first line is `# hapticbus <adapter> 1`**, with the same adapter as in `mod.json`. The number only goes up when older lists can no longer be used.
- Other lines that start with `#`, and empty lines, are ignored.
- Every sound in the list has one of these categories:

| Category | For |
|---|---|
| `sfx` | Sound effects, such as hits and explosions |
| `vocal` | Voices without words, such as shouts, screams and the roar of a boss |
| `footstep` | Footsteps |
| `ui` | Menus and other interface sounds |
| `ambience` | Background sounds, such as wind and rain |
| `other` | Everything that fits nowhere else |

- **Music and speech must not be listed.** There is no category for them, and a list with `music` or `voice` is refused. The name of an attack is speech, even when it is shouted. Also leave out laughing, crying, panting, and every voice you are not sure about.
- **One bad line, and HapticBus does not load the mod.** It names the line. That line may be the one that keeps speech out.
- At least one sound must be sent.
- Largest size: `sounds.tsv` 5 MB (`cri-cuelist` 4 MB), `clips.tsv` 500 KB, `routing.tsv` 60 KB.

HapticBus cannot tell whether a listed sound really is a sound effect. That is up to the people who make and review the mod.

Some lists have names that may contain `*` for any characters, at most four times. **Write the full name wherever you can**: a new sound after a game update then does not vibrate, instead of new speech vibrating by mistake.

## Sound lists

`sounds.tsv` for adapters whose ID ends in `-soundlist`. The first line that is not ignored names the columns: `bytes`, `hash`, `category`, `name`.

```
# hapticbus fmod-soundlist 1
bytes	hash	category	name
48000	00000000000000a1	sfx	example_hit
12000	00000000000000b1	vocal	example_roar
```

| Column | Rule |
|---|---|
| `bytes` | Size of the sound data in bytes, from 1 to 4294967295 |
| `hash` | What the adapter recognises the sound by: 16 lowercase hexadecimal characters. The tool works it out; some adapters use the start of the sound, others its name. `cbf29ce484222325` is not allowed; it means that no fingerprint could be made |
| `category` | One of the [categories](#rules-for-every-list) |
| `name` | 1 to 128 characters. Only for people to read; not used for matching |

- With `xaudio2-soundlist` and `xaudio2-27-soundlist`, a sound is recognised by `bytes` **and** `hash` together, so that pair must be unique. Different sounds can share a hash.
- With `fmod-soundlist`, `fmodex-soundlist` and `serious-soundlist`, only `hash` counts, so **no hash may be there twice**. `bytes` is only for information.
- A listed sound can have the same values as speech or music that is not listed. HapticBus only sees the list and cannot notice this, so compare the list with **all** sounds of the game.
- HapticBus skips further columns, so that later versions can add some. The validator refuses them until they have a meaning.

## Cue lists

`sounds.tsv` for `cri-cuelist`. The columns are different:

```
# hapticbus cri-cuelist 1
sheet	id	index	category	name
ExampleSheet_Battle	101	0	sfx	example_sword_hit
ExampleSheet_Battle	102	1	vocal	example_monster_roar
```

| Column | Rule |
|---|---|
| `sheet` | Name of the cue sheet, at most 100 bytes |
| `id` | Number of the cue, 0 to 999999999 |
| `index` | Its place in the sheet, 0 to 65535 |
| `category` | One of the [categories](#rules-for-every-list) |
| `name` | Name of the cue, at most 128 bytes |

A game can ask for a cue by its number, its place or its name, so within one sheet none of the three may be there twice.

## Routing files

`routing.tsv` is for games where a whole mixer bus, or a whole group of sounds, holds nothing but sound effects. Every line starts with a word that says what the line is. The lines depend on the adapter and cannot be mixed. No column may be empty or longer than 100 bytes.

### `wwise-routing`

| Line | Meaning | Limits |
|---|---|---|
| `library` program | The program that contains Wwise | One of `game.executables`, exactly one line |
| `engine` version | Version of Wwise | Only `wwise-2016.2`, exactly one line |
| `bus` name category further buses… | A bus to send, and the buses it passes on its way to the master bus | 1 to 32 lines, at most 8 further buses each, 40 different buses in all |
| `slot` bus number | Only if the game uses the last effect slot of this bus itself: use slot 0 to 3 instead | One per bus, and the bus must be listed above |

A bus is written as its name or, where nobody knows the name, as its number (ShortID). No bus may be sent that another bus in the list passes through, or its sounds would be sent twice.

```
# hapticbus wwise-routing 1
library	ExampleGame.exe
engine	wwise-2016.2
bus	SFX	sfx	1234567890
bus	Footsteps	footstep	1234567890
```

### `cri-routing`

| Line | Meaning | Limits |
|---|---|---|
| `finalise` function | The closing function of CRI's library, which also identifies the version | `CRIWARE` and 8 capital hexadecimal characters, exactly one line |
| `bus` name category further buses… | A bus to send, and the buses it passes on its way out | 1 to 32 lines, at most 8 further buses each |
| `sound` group name `loop` or `any` category | Only for counting and logging; the first line that fits counts. The name may contain `*` | 1 to 256 lines |
| `mute` bus name | The bus is not sent while a sound with this name plays, for speech that the game plays on the wrong bus. The name may contain `*` | At most 64 lines, and the bus must be listed above |

```
# hapticbus cri-routing 1
finalise	CRIWARE0123ABCD
bus	SE	sfx	MasterOut
sound	SE	*_step_*	any	footstep
sound	SE	*	any	sfx
mute	SE	talk_*
```

### `scream-nca-routing`

| Line | Meaning | Limits |
|---|---|---|
| `group` number category | This volume group may be sent. The category is for sounds whose stem the adapter cannot find out; `named` means that those are not sent | 0 to 63, each once |
| `stem` name category | Category of this kind of sound; `never` means that it is known and not sent | 1 to 160 lines, small letters, digits, `-` and `_`, at most 60 characters |
| `rumble` `hold` | HapticBus may take over the game's own rumble, to add the sound effects to it | At most one line |

A sound is sent only if its group is listed. If its stem is known, that must be listed with a category as well; stems that are not listed are never sent.

## Clip lists

`clips.tsv` for `unity-clips`, where every sound has a name.

```
# hapticbus unity-clips 1
skip	door_talk_*
clip	door_*	sfx
clip	menu_click	ui
```

| Line | Meaning | Limits |
|---|---|---|
| `clip` name category | A sound to send | At least one line |
| `skip` name | Not sent; keeps something out of a wider `clip` line below it | At most 1000 lines |
| `rumble` plug-in function | For games that read a controller themselves but cannot make it rumble: the function the game rumbles with | At most one line, and only `XInputInterface64.dll` with `XInputGamePadSetState` |

- Capital and small letters are the same. The first line that fits a sound counts, and no name may be there twice.
- A name may contain `*`.
- A `skip` line below a `clip` line that already covers it does nothing, so it is refused.
- No column may be longer than 200 bytes.

## Blend

Many games already make the controller rumble. HapticBus **adds** haptics from sound effects on top of that rumble; it does not replace it. `outputs.blend` sets how the two are combined. Everything is optional.

| Field | Range | Default | Meaning |
|---|---|---|---|
| `mode` | `mix`, `max` | `mix` | `mix` adds both, `max` uses the stronger one |
| `nativeGain` | 1–4 | 1 | Strength of the game's own rumble |
| `audioGain` | 0–4 | 1 | Strength of the haptics made from sound effects |
| `duckDb` | 0–24 | 6 | How far the haptics made from sound effects are lowered while the game's own rumble is at full strength, so that the two do not blur |

- **A mod cannot make the game's own rumble weaker or switch it off.** That choice is the player's.
- In `mix`, only the haptics made from sound effects give way; the game's own rumble is not turned down to make room for them. See [how the two are combined](haptics-engine.md#together-with-the-games-own-rumble).

```json
"outputs": {
  "blend": { "audioGain": 0.8, "duckDb": 9 }
}
```

This suits a game whose own rumble is already good: the sound effects are a little weaker, and step back further while the game rumbles.

## Analysis

`outputs.analysis` tunes how sound is turned into haptics by the [haptics engine](haptics-engine.md). Everything is optional; leave it out and the defaults are used.

> **Experimental.** These settings may still change, and a mod that uses them would then feel different. Leave them out for now; the validator warns about them.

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
| `emphasis.enabled` | `true` / `false` | `true` | Add a short pulse on sudden sounds such as gunshots |
| `emphasis.sensitivity` | 0–1 | 0.5 | How easily a pulse is triggered |
| `emphasis.strength` | 0–2 | 1 | How strong the pulse is |
| `emphasis.minIntervalMs` | 10–500 | 40 | Shortest time between two pulses |

- In `analysisBandHz`, `min` must be lower than `max`. If `crossoverHz` lies outside it, only one of the two bands carries any signal. That is allowed, for example to use high frequencies only, but the validator warns about it in case it was not intended.
- At which frequencies a controller vibrates depends on the controller, so a mod cannot set that.

## Planned

These are ideas for later. No adapter reads them yet, so they are not part of the format, and the validator refuses them. Adding them later will not break existing mods.

- Rules that pick buses, events or mixer groups by name, made with Mod Studio.
- Sending certain sounds to certain actuators, such as gunshots to the right trigger (Lv2), and hand-tuned effects (Lv3). Every mod today is Lv1.

Left and right are the two channels of the sound. Low and high are two frequency bands, and each side has both. So on a controller with two rumble motors, the grips do not each get one motor: the low band is meant for the large motor and the high band for the small one, whichever side a sound comes from.

## Validation

Every pull request to hapticbus-mods is validated automatically. To check locally:

```
pip install jsonschema
python scripts/validate.py
```

The validator is stricter than HapticBus: it also refuses fields and columns that it does not know, files that do not belong in a mod, and games with anti-cheat.
