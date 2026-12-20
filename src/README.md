# Source layout (planned)

```
src/
  host/            host app: mod manager, haptics engine, ring buffer, anti-cheat guard, UI
  adapters/
    wwise/         proxy-DLL adapter for Wwise games
    fmod/          proxy-DLL adapter for FMOD games
    unreal/        UE4SS mod: submix buffer listener
    unity/         BepInEx / MelonLoader plugin
  outputs/
    flydigi-apex6/ Flydigi Apex 6 series backend
    dualsense/     Sony DualSense backend
    switch-pro/    Nintendo Switch Pro Controller backend (HD Rumble)
    switch2-pro/   Nintendo Switch 2 Pro Controller backend (HD Rumble 2)
    xinput/        generic rumble backend
  shared/          ring-buffer layout and mod-format types shared by host and adapters
tools/
  mod-studio/      live bus/event browser and mod exporter
schema/
  mod.schema.json  mod format v1 (source of truth; copied to hapticbus-mods)
```

Language and build system are not decided yet; this will be settled in Phase 0.
