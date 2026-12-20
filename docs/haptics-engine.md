# Haptics engine

How HapticBus turns sound effects into vibration on controllers that do not do it themselves. The game has already told us which sounds are effects, so nothing has to be recognised here: this is signal processing only.

Status: a first version exists in the host app, which is not published yet. It has only been tested with synthetic sounds and does not drive a controller yet.

## Overview

One engine runs per actuator (for example the left and the right grip). It takes 48 kHz audio and gives one **haptic frame** every 5 ms. A frame does not depend on the controller; an output for each controller turns frames into its own format.

| Field of a frame | Meaning |
|---|---|
| `lowAmp`, `lowHz` | Strength (0–1) and vibration frequency of the low band |
| `highAmp`, `highHz` | The same for the high band |
| `emphasis` | 0–1, a 20 ms pulse on a sudden sound such as a shot |

The names in `code style` below are the [`outputs.analysis`](mod-format.md#analysis) settings of a mod.

## From sound to frames

1. **Filter.** A 20 Hz high-pass, then `analysisBandHz`.
2. **Split** at `crossoverHz` into a low and a high band (Linkwitz-Riley, 24 dB per octave). The strength of both bands comes from filters, not from a spectrum: 10 ms of sound is too short to tell frequencies below 100 Hz apart.
3. **Follow the level** of each band with `attackMs` and `releaseMs`. A full-scale tone reads about 0 dB.
4. **Gate.** Nothing below `gate.thresholdDb`. Once open, it closes 3 dB lower, or it would flutter.
5. **Compressor**, with make-up gain so that a full-scale sound always gives strength 1. Without it, the gentlest settings would be the strongest at full volume.
6. **Curve.** Strength to the power of `gamma`.
7. **Frequency.** The high band uses the centre of its spectrum, the low band an estimate from the slope of the signal over about 20–40 ms. Each is moved, on a logarithmic scale, to its half of `tactileRangeHz`; the halves meet at the geometric mean.
8. **Emphasis.** Spectral flux: how much does the sound grow in eight octave bands at once, compared with the loudest of the last 30 ms? It counts as a hit if that is well above the median of the last 200 ms. `sensitivity` sets how far above, `minIntervalMs` how soon the next one may follow. The pulse is as strong as the sound, times `strength`.

The 30 ms are a compromise: longer than one stroke of an engine at 35 Hz and above, shorter than the gap between shots at 16 per second.

## Together with the game's own rumble

Haptics from sound effects are laid **over** the rumble that the game already sends; they do not replace it. The rules below exist in the host app and are tested by calculation only. Reading the game's rumble is not implemented yet.

The game's large motor becomes the low band and its small motor the high band, at fixed frequencies to begin with: 160 and 320 Hz. Both layers are combined just before the controller's format. The settings are [`outputs.blend`](mod-format.md#blend) of a mod:

1. The game's layer is multiplied by `nativeGain`, up to full strength.
2. The sound layer is multiplied by `audioGain`, and turned down by up to `duckDb` while the stronger of the game's two motors is at full strength. This keeps the two from blurring.
3. `mix` adds them. When the sum comes near the controller's limit, the sound layer is turned down gradually, so that it never needs more than the room the game's layer leaves. `max` takes the stronger one in each band. `nativeOnly` and `audioOnly` are for comparison.

A common limiter over the sum would also turn down the game's own rumble. Here only the sound layer gives way, so with `mix` and `max` the result is never weaker than the game's layer alone, also after rounding to the steps of the controller's format. The price: while the game rumbles at full strength, sounds add little or nothing.

Not settled yet: "full strength" here is our own limit for the controller, which may be below what the game reaches without HapticBus.

Where a band can only have one frequency, it lies between those of the two layers, nearer to the stronger one.

## From frames to a controller

Every output applies its own limits last, after all settings of the mod and the player.

**Switch Pro Controller** ([protocol notes](protocols/nintendo-switch-pro.md)). Two styles:

- *Crisp* puts three steps into each packet, about 5 ms each (estimated, not measured). Hits are short and hard, but this style leaves the bands at 160 and 320 Hz, so the pitch is lost. On a hit it plays 5 ms high, 10 ms low, then up to three weaker bounces; this shape was chosen by feel, for metal on metal.
- *Pitch* sends one frequency and strength per band. A hit lasts two packets. If several frames fall into one packet, the strongest wins, because an average would hide short hits. The low band is moved to 157–168 Hz, where the controller responds best, and the high band to 250–400 Hz.

Both bands of one side together never exceed 0.5, or 0.71 for at most 15 ms at the start of a hit in the crisp style. The part above 0.5 has to be saved up by quieter moments before it, so that the mean square stays within that of a steady 0.5, also while the game itself rumbles. These limits are our own.

## Delay

300 shots at random moments, from the sound to the first packet that contains the hit (calculated, without a controller):

| Part | Mean | 95 % | Longest |
|---|---|---|---|
| Engine alone | 3 ms | 5 ms | 6 ms |
| With the game writing every 10 ms and a packet every 15–16 ms | 16 ms | 26 ms | 31 ms |

The mean meets the 20 ms target; the slowest cases do not, because they wait for the game and then for the next packet. The controller's [own delay](protocols/README.md#latency) comes on top.

## What it cannot do

- **The gate does not keep music or voices out.** If they get this far at normal volume, they vibrate like any other sound. They have to be removed in the game, by `routing` or a sound list.
- An engine below about 30 Hz can still be taken for a row of hits.
- Settings per `mapping` entry have no effect yet: the game sends a single stereo mix.
