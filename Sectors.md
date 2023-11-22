Sectors are a special volume that is used in the enabling, disabling, unloading, and loading of:
- renderers, colliders, and shapes (via groups)
- lights and audio sources (also via groups)
- numerous logic scripts, such as rafts and orbs (by setting the sector property)

## Creation

Create an OWTriggerVolume and then add the Sector component.

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/f3859a21-e81c-493c-ad03-ba6888c965f5)

You can also have use the "Trigger Root" property as where you want the OWTriggerVolume to be, if you want it to be on a separate GameObject.

## Subsectors

Sectors can have child sectors, also called subsectors.  
Usually they are smaller than the parent sector, so being in a child also means being in the parent. (In fact, the base game usually ties a collision group to the parent sector, so it is impossible to be in the child sector if you're not in the parent sector.)  
This is useful for only loading sections of an area rather than the whole area.

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/290f4a79-d342-4372-96a6-62fd5944d7f9)

## Sector excluding

If you put a VolumeExcluder component next to the sector, then being in that excluder's OWTriggerVolume will mean that you are no longer in the sector.  
For example, being in the Ember Twin cave sector means that you will not be in the Ember Twin outside sector, even though the outside sector encompasses the cave sector.

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/7155fa3b-d778-407d-89de-dad1e900f7bb)



# Groups

A group is a component that is tied to a sector to control the enabling/disabling of other components.

Any child component should be affected by the appropriate group on the parent.  
For example, SectorCullGroup is used to cull Renderers.
###### TODO list all the group types and maybe provide images for each

# NH Note

NH automatically assigns sectors to many scripts and sets up groups (unless you use keepLoaded), so most of the time you do not have to create a Sector and assign it, or make groups, unless you were making subsectors for more granular loading/unloading.  
However, this does not work for all scripts (e.g. rafts), so sometimes you may have to create your own sector anyway.