OWTriggerVolume is a general volume that is used in various places from [forces and fluids](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Effect-volumes) to [loading and unloading](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Sectors).

###### TODO volume in the inspector

Creating them is easy:
1. First, add any kind of shape or collider
1. Add the OWTriggerVolume
   - If using collider, it should be set as a trigger and the GameObject layer should be set to "BasicEffectVolume".  
     If using shape, its collision mode should be set as volume.  
     This should be done automatically upon adding the OWTriggerVolume component.
1. Edit the shape/collider as you see fit

You can also put EntrywayTriggers on child GameObjects of the OWTriggerVolume GameObject.  
These trigger act as "doorways" that you can use to enter/exit the volume, depending on which way something goes through it

###### TODO show image including red line

The exit direction is indicated by the red line.
