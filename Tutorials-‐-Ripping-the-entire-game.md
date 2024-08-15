Requires [outer-wilds-unity-assets](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki#outer-wilds-unity-assets) and 27.4 GB of free disk space

1. Download [this specific version of AssetRipper](https://github.com/AssetRipper/AssetRipper/releases/0.3.4.0).
1. Change `Shader Export Format` to `Yaml Asset` and check `Ignore Engine Assets`. Leave all other settings at defaults.
1. Open and export the entire game.
1. Delete `Scripts`, `Plugins`, and `Editor` in `Assets`. Delete `Packages` in `ExportedProject`.
1. From outer-wilds-unity-assets, put `Assembly-CSharp`, `Dlls`, `Plugins`, and `Editor` into `Assets`. Put `Packages` into `ExportedProject`.
1. Create a backup of `Assets/Shader` and `Assets/Resources/shaders`, as script errors can lead to corruption of shaders.
1. Open `ExportedProject` in [Unity 2019.4.39f1](https://unity.com/releases/editor/whats-new/2019.4.39). The `Scenes` folder has all the levels of the game. You'll probably want `SolarSystem`.
1. If you want to see planets, you have 2 options:
    1. Go to `Tools > Load All Streaming Bundles` or `Tools > Streaming Mesh Manager`.\
This will show high-quality meshes but not high-quality textures, and **does not persist** when reloading the scene.
    1. Use the [unstreamer](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Tools-%E2%80%90-Unstreamer).\
This will persist when reloading the scene, and can also (optionally) show high-quality textures, at the cost of taking more time.

---

# WIP new guide, DOES NOT WORK

Requires [outer-wilds-unity-assets](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki#outer-wilds-unity-assets) and 27.4 GB of free disk space

1. Download [the latest version of AssetRipper](https://github.com/AssetRipper/AssetRipper/releases/latest).\
Scroll down on that page a bit to see the zip files under Assets. You probably want the win_x64, assuming you're using Windows.
1. In `View > Settings`, change `Shader Export Format` to `Yaml Asset`. Leave all other settings at defaults.\
Click `Save` at the bottom to save the settings. You can save the settings to disk if you don't want to have to change this every time you open AssetRipper.
1. In `View > Configuration Files`, go to `EngineResourceData` and load a file that only has `{}` in it.\
You can just create this file yourself in notepad or something, the file name does not matter.
1. Go to `File > Open Folder` and select the game folder (e.g. `C:\Program Files (x86)\Steam\steamapps\common\Outer Wilds`)
1. Go to `View > Commands`, select a folder, and click `Export Unity Project`.
1. Delete `Scripts`, `Plugins`, and `Editor` in `Assets`. Delete `Packages` in `ExportedProject`.
1. From outer-wilds-unity-assets, put `Assembly-CSharp`, `Dlls`, `Plugins`, and `Editor` into `Assets`. Put `Packages` into `ExportedProject`.
1. Create a backup of `Assets/Shader` and `Assets/Resources/shaders`, as script errors can lead to corruption of shaders.
1. Open `ExportedProject` in [Unity 2019.4.39f1](https://unity.com/releases/editor/whats-new/2019.4.39). The `Scenes` folder has all the levels of the game. You'll probably want `SolarSystem`.
1. If you want to see planets, you have 2 options:
    1. Go to `Tools > Load All Streaming Bundles` or `Tools > Streaming Mesh Manager`.\
This will show high-quality meshes but not high-quality textures, and **does not persist** when reloading the scene.
    1. Use the [unstreamer](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Tools-%E2%80%90-Unstreamer).\
This will persist when reloading the scene, and can also (optionally) show high-quality textures, at the cost of taking more time.
