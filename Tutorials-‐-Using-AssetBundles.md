[tutorial video reference](https://www.youtube.com/watch?v=n9G7rHHhHGk&t=1176s)

[unity docs reference](https://docs.unity3d.com/Packages/com.unity.assetbundlebrowser@1.7/manual/index.html)

# Exporting prefab into bundle

1. Go to `Window > AssetBundle Browser`
1. Drag your prefab into the left side of the Configure window and create a bundle with it.\
If there's already a bundle there, you can also click on the bundle and then drag the prefab into the right side to add the prefab to the bundle.\
It's up to you how you want to organize your bundles, but all you really need to keep in mind is that you don't need to drag in every sub-prefab or material, because they will get added automatically (shown as greyed out)
2. Go to Build tab, and change the Output Path to the desired location (this will either be a folder in your code project (the one with the .csproj file in it) or a folder in your mod folder (the one in `OuterWildsModManager/OWML/Mods`)
3. Click Build! That's it! It's easy.

![image](https://github.com/user-attachments/assets/efd6375e-a01a-4e82-96ea-7224d81a8895)

# Importing prefab into New Horizons

See the examples [here](https://nh.outerwildsmods.com/guides/details/#examples)

# Important Github note

Individual files can not be larger than 100mb. Github will not let you commit them.

Either remove and gitignore your bundles if they get too big, or split up the bundles into multiple smaller ones (e.g. moving textures to its own bundle) by dragging the assets out.

Using NH, you need to [preload](https://nh.outerwildsmods.com/schemas/addon-manifest-schema/#preloadAssetBundles) these other bundles before loading the bundle with the prefabs as normal