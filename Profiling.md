# How to use the unity profiler with Outer Wilds
1. Create or open any [Unity 2019.4.39f1](https://unity.com/releases/editor/whats-new/2019.4.39) project
2. Create a PC build with `Development Build`, `Autoconnect Profiler`, and `Deep Profiling Support` turned on
3. Copy `UnityPlayer.dll` and `WinPixEventRuntime.dll` from your build folder into the Outer Wilds folder
4. Copy `boot.config` from your whatever_Data folder into `OuterWilds_Data`
5. In editor, open the profiler (Window > Analysis > Profiler, or the keyboard shortcut Ctrl + 7). When you start the game, the profiler should automatically connect
---
- Having deep profile enabled will reduce performance but show all scripts timings rather than just some of them
- If you replaced `mono-2.0-bdwgc.dll` to get line numbers, you'll have to undo that (by replacing it with the original or verifying game files if you don't have the original)
- You have to rebuild and copy `boot.config` every time you open unity editor
- If the `GPU Usage` profiler module doesn't work, you may have to go into `boot.config` and change `gfx-enable-gfx-jobs` and `gfx-enable-native-gfx-jobs` to 0
---
This will also work for other games. Just make sure to match the Unity versions and `Target Platform` Also, I don't think 32-bit builds have `WinPixEventRuntime.dll`