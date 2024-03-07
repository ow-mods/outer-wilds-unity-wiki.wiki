Most of the sections [here](https://nh.outerwildsmods.com/schemas/body-schema/defs/volumesmodule/) in the NH docs are one-to-one with the corresponding unity components, so you should use those as reference.<br>In fact, you should probably just use NH to make the volumes, unless it's more convenient to do it in unity or you need that extra bit of customization.

---

# General

EffectVolumes use OWTriggerVolumes, so much of the process is the same as [creating OWTriggerVolumes](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Volumes-%E2%80%90-Trigger-volumes).

## Creation

Add the EffectVolume subclass after adding the OWTriggerVolume.

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/cf5aa915-63d9-4117-b508-efd88e1235e6)

For documentation on layer and priority, see the NH docs for [layer](https://nh.outerwildsmods.com/schemas/body-schema/defs/audiovolumeinfo/#layer) and [priority](https://nh.outerwildsmods.com/schemas/body-schema/defs/audiovolumeinfo/#priority)


## Forces
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/07b0c7c6-f0dd-4322-99e0-be9e3ceca837)

ForceVolumes accelerate objects with a ForceDetector component (like the player) in a certain direction.

They usually have obvious parameters for changing how the force acts. For example, in the screenshot, the DirectionalForceVolume has properties for the direction that the force will push things in, and the magnitude that decides how strong the force will be.

Alignment means that the pushed object will rotate to align with the direction of the force. It has its own priority.

Inheritable makes it so that the volume passes on forces applied to its parent body. For example, the Zero-G Cave volume has this enabled, so the player is still affected by the planet's orbit instead of truly being acted on by zero force.



## Fluids
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/60383519-1ca8-49a8-a3c9-0b2aab29d958)

Like forces, FluidVolumes accelerate an object with a FluidDetector component (like the player) in a certain direction. However, they also exhibit drag (the strength of which is controlled by the "density" property) and can apply an angular acceleration (making the object spin).

Similar to ForceVolumes, there are properties for direction and magnitude.

Different fluid types have various effects. For example, the AIR type doesn't muffle audio and plays a wind sound if the player is moving through the volume fast enough.

See [NH docs](https://nh.outerwildsmods.com/schemas/body-schema/defs/fluidvolumeinfo/) for more info.


## Audio
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/d6e46355-bacf-4de2-b711-a576026d0519)

The above image uses trigger volume override to set its associated trigger volume, but normally it's enough to put the OWTriggerVolume component on the same GameObject as the AudioVolume.

See [NH docs](https://nh.outerwildsmods.com/schemas/body-schema/defs/audiovolumeinfo/) for more info.



## Other
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/3906c790-435f-48d3-a648-bfe4ccfaddb2)

As said at the top of this page, please see the NH docs for information on the various volume types and their properties.