Requires [outer-wilds-unity-assets](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki#outer-wilds-unity-assets)

###### TODO transfer this in text/image form to here

---

### [Old features video, is age restricted so Shoe cannot watch it](https://youtu.be/n9G7rHHhHGk)
Points missed in video:
- Go to Window > AssetBundle Browser to see the bundle building tool
- Nomai ruins all have collision now, that note in the video is no longer true
- For custom BRDF in ur prefabs, put a BRDFManager with the registry on your prefab, and it'll show up properly in game
- For custom ambient lights, you make a 2d image and then do cylindrical projection to cubemap (setting in texture importer). X axis is time of day and y axis is floor at top to wall at middle to ceiling at bottom
