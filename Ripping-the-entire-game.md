This requires [outer-wilds-unity-assets](https://github.com/ow-mods/outer-wilds-unity-assets) to use.

1. Download the [latest nightly of AssetRipper](https://nightly.link/AssetRipper/AssetRipper/workflows/publish/master/AssetRipper_win_x64.zip).
1. Change `Shader Export Format` to `Yaml Asset` and check `Ignore Engine Assets` if you want nicer looking shaders. All other settings can be left at defaults.
1. Open and export the entire game.
1. Delete `Scripts`, `Plugins`, and `Editor` in `Assets`. Delete `Packages` in `ExportedProject`.
1. From this repository, put `Assembly-CSharp`, `Dlls`, `Plugins`, and `Editor` into `Assets`. Put `Packages` into `ExportedProject`.
1. Open `ExportedProject` in [Unity 2019.4.39f1](https://unity.com/releases/editor/whats-new/2019.4.39).
1. If you want to see streamed things, go to `Window > Outer Wilds > Streaming Mesh Manager` or `Tools > Load All Streaming Bundles`.
