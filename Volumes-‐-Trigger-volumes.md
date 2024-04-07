OWTriggerVolume is a general volume that is used in various places from [forces and fluids](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Volumes-%E2%80%90-Effect-volumes) to [loading and unloading](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Volumes-%E2%80%90-Sectors).

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/b597221c-6917-4afd-b1ca-f2bc6ba2e403)

# Creation
1. First, add any kind of Shape or Collider
1. Add the OWTriggerVolume
   - If using Collider, it should be set as a trigger and the GameObject layer should be set to "BasicEffectVolume".
   - If using Shape, its collision mode should be set as volume.
   - This should be all done automatically upon adding the OWTriggerVolume component, **if you add the Shape or Collider first**.\
You can right click on the OWTriggerVolume and click `Reset` to call the same function that does this stuff automatically when you add the component.
1. Edit the Shape/Collider as you see fit

You can also put EntrywayTriggers on child GameObjects of the OWTriggerVolume GameObject.  
These trigger act as "doorways" that you can use to enter/exit the volume, depending on which way something goes through it

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/2e0dd133-709f-4feb-b63f-0274b21bd949)

The exit direction is indicated by the red line.
