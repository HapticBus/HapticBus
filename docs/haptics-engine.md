# Haptics engine

The base that all controllers share: it decides which haptic features a sound gets. A [controller engine](architecture.md#controller-engines) for each kind of controller builds on it. The game has already told us which sounds are effects, so nothing has to be recognised here: this is signal processing only.

Status: a first version exists in the host app, which is not published yet. It has been used in one game, with a Switch Pro Controller. The [delay](#delay) below was calculated with synthetic sounds.

The Flydigi Apex 6 has an [empty controller engine](architecture.md#flydigi-apex-6-an-empty-controller-engine): it gets the sounds before this step, so nothing on this page applies to it.

## Overview

One engine runs per actuator (for example the left and the right grip). It takes 48 kHz audio and gives one **haptic frame** every 5 ms. A frame does not depend on the controller; the controller engines turn frames into each controller's own format.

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
7. **Frequency.** The high band uses the centre of its spectrum, the low band an estimate from the slope of the signal over about 20–40 ms. Each is moved, on a logarithmic scale, to its half of the range that hands can feel, 40–320 Hz by default; the halves meet at the geometric mean. That range belongs to the controller, so a mod cannot set it.
8. **Emphasis.** Spectral flux: how much does the sound grow in eight octave bands at once, compared with the loudest of the last 30 ms? It counts as a hit if that is well above the median of the last 200 ms. `sensitivity` sets how far above, `minIntervalMs` how soon the next one may follow. The pulse is as strong as the sound, times `strength`.

The 30 ms are a compromise: longer than one stroke of an engine at 35 Hz and above, shorter than the gap between shots at 16 per second.

## Together with the game's own rumble

Haptics from sound effects are laid **over** the rumble that the game already sends; they do not replace it.

This works in our own build, which has not been released yet. The adapter in the game reads the rumble that the game sends through XInput. The host app then takes over: the game's rumble no longer goes to the controller directly, but is added to the haptics from sound effects, so that only one program sends vibration.

- **Tried:** in one game, on a Switch Pro Controller over USB: the game's rumble alone, both together, and the sound effects alone.
- **Not tried yet:** Bluetooth, long sessions, and other controllers.

The game's large motor becomes the low band and its small motor the high band. Both layers are combined just before the controller's format. The settings are [`outputs.blend`](mod-format.md#blend) of a mod:

1. The game's layer is multiplied by `nativeGain`, up to full strength.
2. The sound layer is multiplied by `audioGain`, and turned down by up to `duckDb` while the stronger of the game's two motors is at full strength. This keeps the two from blurring.
3. `mix` adds them. When a band comes near the controller's limit, the sound layer is turned down gradually, so that it never needs more than the room the game's layer leaves. `max` takes the stronger one in each band. For comparison, the app can also use only one of the two layers; a mod cannot ask for that.

A common limiter over the sum would also turn down the game's own rumble. Here only the sound layer gives way, so with `mix` and `max` the result is never weaker than the game's layer alone, also after rounding to the steps of the controller's format. The price: while the game rumbles at full strength, sounds add little or nothing.

Full strength of the game's layer means what the player gets without HapticBus. It is not turned down to a limit of ours.

Where a band can only have one frequency, it lies between those of the two layers, nearer to the stronger one.

## From frames to a controller

Every controller engine applies its own limits last, after all settings of the mod and the player.

**Switch Pro Controller** ([protocol notes](protocols/nintendo-switch-pro.md)). Two styles:

- *Crisp* puts three steps into each packet, about 5 ms each (estimated, not measured). Hits are short and hard, but this style leaves the bands at 160 and 320 Hz, so the pitch is lost. On a hit it plays 5 ms high, 10 ms low, then up to three weaker bounces; this shape was chosen by feel, for metal on metal.
- *Pitch* sends one frequency and strength per band. A hit lasts two packets. If several frames fall into one packet, the strongest wins, because an average would hide short hits. The low band is moved to 157–168 Hz, where the controller responds best, and the high band to 250–400 Hz.

The game's own rumble is sent as [SDL](https://github.com/libsdl-org/SDL/blob/main/src/joystick/hidapi/SDL_hidapi_switch.c) does it: 150 Hz in both bands, the same on both sides, amplitude 1.0 per band at full strength. Steam probably does the same: at a game's strongest setting, the controller's motion sensor showed about 150 Hz, and slightly more shaking than a total of 1.7 from us. The exact total is unknown, because above about 1.4 the controller hardly shakes more.

Sound may become just as strong, and no band ever goes above 1.0, also with both layers added. 1.0 is the highest that the community's notes call safe for one band; they do not say whether both may reach it at once. It is not an official number, long use has not been tested, and [our own tests](protocols/nintendo-switch-pro.md#safety) have had both bands at 1.0 only in a few pulses of up to 0.3 seconds. In the crisp style, lasting sounds on their own stay at or below 0.8 in the low band and 0.4 in the high one, unless `audioGain` is above 1. Only hits reach 1.0.

While the game rumbles, the crisp style also sends normal packets, with one frequency and strength per band. According to the community's notes, the three steps keep the frequency of the packet before, so a hit would play at 150 Hz and lose its hard start. Instead, a hit puts the high band at 320 Hz for two packets, about 30 ms, while the low band goes on as the game wants it. In a blind comparison over a strong steady rumble, one tester picked this in all three rounds, and never a hit of a single packet. Over 0.85 in both bands, the same tester still noticed it in all three rounds, though only the frequency changed. Over a game's rumble at full strength it has not been tried. A hit that is weaker than the game's rumble keeps the frequency between the two, so that faint sounds do not turn into hard knocks. After the game's rumble ends, one more normal packet puts the bands back to 160 and 320 Hz. At low strength, that change of format felt smooth to the same tester.

## Delay

300 shots at random moments, from the sound to the first packet that contains the hit (calculated, without a controller):

| Part | Mean | 95 % | Longest |
|---|---|---|---|
| Engine alone | 3 ms | 5 ms | 6 ms |
| With the game writing every 10 ms and a packet every 15–16 ms | 16 ms | 26 ms | 31 ms |

The mean meets the 20 ms target; the slowest cases do not, because they wait for the game and then for the next packet. The controller's [own delay](protocols/README.md#latency) comes on top.

## What it cannot do

- **The gate does not keep music or voices out.** If they get this far at normal volume, they vibrate like any other sound. They have to be kept out in the game, by the mod's list.
- An engine below about 30 Hz can still be taken for a row of hits.
- Different sounds cannot get different settings yet: the game sends a single stereo mix.
