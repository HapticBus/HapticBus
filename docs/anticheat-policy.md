# Anti-cheat policy

HapticBus works by loading an adapter into the game process. Anti-cheat systems treat that as tampering, and players can get banned. To protect players and the project:

1. **The host never injects into a game while its anti-cheat is running.** Before loading an adapter, the host checks for known anti-cheat services and modules, and refuses if it finds one.
2. **Every mod must declare the game's anti-cheat** in `game.antiCheat`.
3. **Mods for games with anti-cheat are not accepted for now**, not even if the game has an official way to play without it, such as an offline mode. The host cannot yet make sure that the anti-cheat really is not running, so it does not switch on a mod whose `game.antiCheat` is anything but `none`.
4. **Kernel anti-cheat in online-only games (e.g. Vanguard, ACE) is out of scope.** Mods for those games will be rejected.
5. Online multiplayer is never a supported use, even where a mod is accepted.

If you are unsure what a game uses, check the game's install folder for `EasyAntiCheat`, `BattlEye` and similar directories, and also its store page: some, such as VAC, leave no files in the folder.

This policy can only become stricter for a given game, never looser, without a public discussion.
