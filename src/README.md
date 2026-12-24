# Source layout (planned)

```
src/
  host/            host app: mods, controller check, ring buffer, anti-cheat guard, UI
  haptics/         haptics engine: the base that all controllers share
  adapters/
    wwise/         proxy-DLL adapter for Wwise games
    fmod/          proxy-DLL adapter for FMOD games
    unreal/        UE4SS mod: submix buffer listener
    unity/         BepInEx / MelonLoader plugin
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

Language and build system are not decided yet; this will be settled in Phase 0.
