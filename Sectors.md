Sectors are a special volume that is used in the enabling, disabling, unloading, and loading of:
- renderers, colliders, and shapes (via groups)
- lights and audio sources (also via groups)
- numerous logic scripts, such as rafts and orbs (by setting the sector property)

To make one, create a trigger volume and then add the Sector component.

### Groups

A group is a component that is tied to a sector to control the enabling/disabling of other components.

Any child component should be affected by the appropriate group on the parent.  
For example, SectorCullGroup is used to cull Renderers