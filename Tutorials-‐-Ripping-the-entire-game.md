Requires [outer-wilds-unity-assets](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki#outer-wilds-unity-assets) and 27.4 GB of free disk space

1. Download [this specific version of AssetRipper (Windows)](https://github.com/AssetRipper/AssetRipper/releases/download/0.3.4.0/AssetRipper_win_x64.zip) or [this one (Linux)](https://github.com/AssetRipper/AssetRipper/releases/download/0.3.4.0/AssetRipper_linux_x64.zip).
1. Change `Shader Export Format` to `Yaml Asset` and check `Ignore Engine Assets` if you want nicer looking shaders. All other settings can be left at defaults.
1. Open and export the entire game.
1. Delete `Scripts`, `Plugins`, and `Editor` in `Assets`. Delete `Packages` in `ExportedProject`.
1. From outer-wilds-unity-assets, put `Assembly-CSharp`, `Dlls`, `Plugins`, and `Editor` into `Assets`. Put `Packages` into `ExportedProject`.
1. Create a backup of `Assets/Shader` and `Assets/Resources/shaders`, as script errors can lead to corruption of shaders.
1. Open `ExportedProject` in [Unity 2019.4.39f1](https://unity.com/releases/editor/whats-new/2019.4.39).
1. If you want to see streamed things, go to `Window > Outer Wilds > Streaming Mesh Manager` or `Tools > Load All Streaming Bundles`.
