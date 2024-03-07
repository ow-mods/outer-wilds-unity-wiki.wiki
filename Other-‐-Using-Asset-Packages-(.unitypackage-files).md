Check the [Unity Docs](https://docs.unity3d.com/Manual/AssetPackages.html) for more info.

---

This is how you bring content from unity project to unity project (e.g. from your game rip to your mod project)

###### TODO rewrite this better and add images

### Unstreamifying
At some point I will make tool to select an object and unstreamify all of its meshes, but for now you have to do it manually.

#### Meshes
remove streaming components

replace meshes with ones from the folder

#### Textures
in each material,
look at each property. for the texture properties, replace each material starting with "LOD_" with the same texture name without "LOD_".
some textures are just blank instead of having a "LOD_" version, such as the dream world reflection/refraction maps.