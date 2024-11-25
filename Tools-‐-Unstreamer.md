The game uses a dynamic loading system to save memory and increase performance. This means assets (specifically, high-quality meshes and textures) do not exist in scenes/prefabs/materials and have to be loaded through this separate mechanism.

This tool undoes this dynamic process, permanently baking the assets into the scenes/prefabs/materials. This is useful for when you want these assets [in your own projects](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Tutorials-%E2%80%90-Taking-prefabs-from-your-game-rip), or [in modelling software](https://docs.unity3d.com/Packages/com.unity.formats.fbx@5.1/manual/export-gameobjects.html).

Everything in this tool is fully undo-able with ctrl-z.

# The tool

![image](https://github.com/user-attachments/assets/640b55f9-85cd-4290-a034-dadfa5c6789f)

## For individual objects

Select the object you want to unstream, and then go to `Tools > Unstream > All For Handles Under Selected`. If you only want meshes or textures (instead of both) to be unstreamed (e.g. to save memory and loading time), use the buttons for those instead.

## For whole planets

The `All`/`Textures For Handles Under Selected` buttons can miss a few textures, leaving them low-quality, which may be undesireable. The only way around this is to unstream textures for the entire planet.\
You can do this by selecting the desired planet body (or `SolarSystemRoot` for all planets) and clicking `Tools > Unstream > Textures For Groups Under Selected`. This may take some time, as it unstreams every texture for the planet/all planets.\
You can then use the `All`/`Meshes For Handles Under Selected` buttons as normal.

This only fixes a few textures (e.g. the murals in the campfire houses in the Stranger), so it's not the end of the world if you don't do this.