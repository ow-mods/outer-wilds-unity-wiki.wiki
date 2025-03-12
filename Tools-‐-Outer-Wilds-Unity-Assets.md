# What this is
[Outer Wilds Unity Assets](https://github.com/ow-mods/outer-wilds-unity-assets) is a version of [the Outer Wilds Unity Template](https://github.com/ow-mods/outer-wilds-unity-template) that has a more game assets (e.g. full decompiled scripts) and more tools (e.g. stick and align tool).

The goal of this repository is:
1. To contain harder-to-rip assets from base game, such as the Nomai ruins building kit.
2. To contain tools that make it easier to work in editor and to extract assets from Outer Wilds.

Pretty much everything in here is very legally gray (especially some of the editor scripts, which came directly from Mobius developer Logan), so DO NOT SHARE THESE PUBLICLY.\
The only legal protection I have is that this is a private invite-only repository.

Of course, you can use these in your own projects (that is the point of the repository!), just be careful that they aren't made public by accident.

## Current features
- Every script the game uses, including visualization gizmos for easier design
- Full Nomai ruins architecture kit, courtesy of Trifid, Bird, and Etherpod
- YAML shaders taken straight from base game (so the graphics look identical to those in game)
- Base game BDRF maps, and an editor tool to insert your own, recreated from [Mobius's Unity stream](https://www.youtube.com/watch?v=Ww12q6HsmJA)
- A player reference with proper post processing and camera (good for design)
- Various tools for various things (like shaders, ambient lights, etc. See other wiki pages for tools and usage)
- A custom scene view draw mode for viewing vertex colors on meshes, recreated from Mobius's Unity stream
- Input system actions from base game (to get OWInput working in editor)
- A tool to view streamed assets in editor (useful for rips), courtesy of Nebula, and a tool to undo the process (see unstreamer wiki page)
- Prefab Editing Environment that has a light that is used when editing prefabs. You can move the light in that scene and it will change the light position in prefab mode (blue background).
- All the tools used when making [The Outsider](https://outerwildsmods.com/mods/theoutsider/), courtesy of [Streetlights Behind the Trees](https://www.youtube.com/user/Sapphire12367)!!!!

# How to access
1. Go to the [modding Discord](https://discord.gg/9vE5aHxcF9)
1. Ask Pikpik, Wyrm, MegaPiggy, JohnCorby, or Bird for an invite.
1. Give them your GitHub username and what you are going to do with the repository.

## Why is it like this?
As said above, this repository contains assets used by Outer Wilds. We make this repository private to give us a legal shield, as it makes sure we know who uses these and that they have a legitimate reason to need them.

We _could_ separate out the tools that don't rely on base game assets into a separate repository, but that makes maintenance and updating harder. It's much easier for us to just have one, even if it means there's an extra step for users.

# Why would I need this?
These are the main usages I see for needing Unity Assets:
1. You want to make a game rip to extract assets into modeling software or other games
1. You have a mod where you make prefabs in editor, and those prefabs use base game assets (e.g. Nomai props)
1. You want editor tools like stick-and-align because they make working in editor easier

If you don't do these things, you can probably get by without getting access. You can make a mod entirely without these tools (e.g. only using NH, making your own Unity project, or using the older Outer Wilds Unity Template). You can even make a game rip without Unity Assets, you just don't get things like the unstreamer which means more work on your end.
