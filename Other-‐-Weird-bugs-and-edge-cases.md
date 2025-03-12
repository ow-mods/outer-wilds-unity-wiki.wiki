Modding and Unity are fickle things, so sometimes [Outer Wilds Unity Assets](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Tools-%E2%80%90-Outer-Wilds-Unity-Assets-repository) likes to be silly and break a little bit. This page is for documenting those bugs and how to fix them.

# Bad lighting
Sometimes the YAML shaders we use to make the game look accurate in editor break when in unlit mode (the lightbulb icon in the top left of the Scene tab).\
There are a few ways this can happen.

## Everything is black unless I am close to an object
Go to Visuals > Edit Scene View.\
This is supposed to run automatically, but every so often it doesn't.

## Everything is black/grey/white, and/or I see no textures other than ambient occlusion and other post processing effects
I have no idea why this happens, and it seems to happen for everyone but myself (JohnCorby).\
Simply open any scene (including the scene you're already in) and it will go away. Thank pikpik_carrot for finding that solution.

## Everything is white or multi-colored.
![image](https://github.com/user-attachments/assets/1f5e7c6a-3b7d-4d51-8528-dd012f6d7f49)\
Check that this says `Shaded` instead of `Vertex Color`.

# I don't see post processing things anymore!
You are not in a scene with a PlayerReference.\
Open Test Scene and modify or duplicate it instead of making another scene from scratch. This will ensure things are set up properly.

# BRDF looks broken
Same idea as above, you aren't in a scene with a BRDFManager.\
Open Test Scene and modify or duplicate it instead of making another scene from scratch. This will ensure things are set up properly.\
Once you have a BRDFManager with its registry property set, go to Visuals > Reload BRDFs and that should fix it.