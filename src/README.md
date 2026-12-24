# Source layout (planned)

```
src/
  host/            host app: mods, controller check, ring buffer, anti-cheat guard, UI
  haptics/         haptics engine: the base that all controllers share
  adapters/        one proxy DLL each
    xaudio2/       XAudio2 2.9 and 2.7
    fmod/          FMOD Core and FMOD Ex
    wwise/         Wwise
    cri/           CRI ADX2, in Unity games and built into the game's program
    unity/         Unity's built-in audio
    serious/       Serious Engine
    scream-nca/    SCREAM/NCA
    unreal/        Unreal Engine's own audio (not started)
  controllers/     controller engines
    flydigi-apex6/ Flydigi Apex 6 series: empty, hands the sounds to Flydigi's engine
    dualsense/     Sony DualSense
    switch-pro/    Nintendo Switch Pro Controller (HD Rumble)
    switch2-pro/   Nintendo Switch 2 Pro Controller (HD Rumble 2)
    xinput/        any controller with rumble motors
  shared/          ring-buffer layout and mod-format types shared by host and adapters
tools/
  mod-studio/      live bus/event browser and mod exporter
schema/
  mod.schema.json  mod format v1 (source of truth; copied to hapticbus-mods)
```

The source code has not been published yet. The host app, the haptics engine and the controller engines are written in C# (.NET 10), the adapters in C++ (MSVC).
