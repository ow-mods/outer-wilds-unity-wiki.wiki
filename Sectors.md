Sectors are a special volume that is used in the enabling, disabling, unloading, and loading of:
- renderers, colliders, and shapes (via groups)
- lights and audio sources (also via groups)
- numerous logic scripts, such as rafts and orbs (by setting the sector property)

## Creation

Create an OWTriggerVolume and then add the Sector component.

###### TODO image of inspector

## Subsectors

Sectors can have child sectors, also called subsectors. Usually they are smaller than the parent sector, so being in a child also means being in the parent. (In fact, the base game usually ties a collision group to the parent sector, so it is impossible to be in the child sector if you're not in the parent sector.) This is useful for only loading sections of an area rather than the whole area.

###### TODO image of hierarchy

## Sector excluding

If you put a VolumeExcluder component next to the sector, then being in that excluder's OWTriggerVolume will mean that you are no longer in the sector. For example, being in an Ember Twin cave means that you will not be in the Ember Twin outside sector, even though the outside sector encompasses the cave sector.

###### TODO check that this is accurate, potentially provide picture of ET cave
###### TODO: I don't remember why this is useful :P

# Groups

A group is a component that is tied to a sector to control the enabling/disabling of other components.

Any child component should be affected by the appropriate group on the parent.  
For example, SectorCullGroup is used to cull Renderers.
###### TODO list all the group types and maybe provide images for each

# NH Note

NH automatically assigns sectors to many scripts and sets up groups (unless you use keepLoaded), so most of the time you do not have to create a Sector and assign it, or make groups, unless you were making subsectors for more granular loading/unloading.  
However, this does not work for all scripts (e.g. rafts), so sometimes you may have to create your own sector anyway.