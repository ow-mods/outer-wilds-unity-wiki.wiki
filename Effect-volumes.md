Most of the sections [here](https://nh.outerwildsmods.com/Schemas/body_schema.html#Volumes) in the NH docs are one-to-one with the corresponding unity components, so you should use those as reference.<br>In fact, you should probably just use NH to make the volumes, unless it's more convenient to do it in unity or you need that extra bit of customization.

---

# General

EffectVolumes use OWTriggerVolumes so much of the process is the same as [creating OWTriggerVolumes](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Trigger-volumes).

## Creation

Add the effect volume subclass after the OWTriggerVolume.

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/cf5aa915-63d9-4117-b508-efd88e1235e6)

For documentation on layer and priority, see the nh docs for [layer](https://nh.outerwildsmods.com/Schemas/body_schema.html#Volumes_audioVolumes_items_layer) and [priority](https://nh.outerwildsmods.com/Schemas/body_schema.html#Volumes_audioVolumes_items_priority)


## Forces
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/07b0c7c6-f0dd-4322-99e0-be9e3ceca837)

Force volumes accelerate things with a ForceDetector (like the player) in a certain direction.

They usually have obvious parameters for changing how the force acts. For example, in the screenshot, directional force volume has property for a direction and a magnitude that the force will push things.

Alignment means that the pushed thing will align with force direction. It has its own priority.

Inheritable means that means that the volume will include the forces applied on the parent body. For example, zero g volumes will have this enabled so that you will still be affected by the planet orbiting instead of being having truly zero force.



## Fluids
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/60383519-1ca8-49a8-a3c9-0b2aab29d958)

Like forces, fluids accelerate a FluidDetector (like the player) in a certain direction. However, they also exhibit drag in a viscosity-like effect (called "density") and can apply an angular acceleration (spinning).

The screenshot is similar to the force volume screenshot where there is an obvious direction vector and magnitude.

Different fluid types have various effects. For example, the AIR type makes audio not muffled and plays a wind sound when you're going fast enough.

See [NH docs](https://nh.outerwildsmods.com/Schemas/body_schema.html#Volumes_fluidVolumes) for more info.


## Audio
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/d6e46355-bacf-4de2-b711-a576026d0519)

The above image has a trigger volume override, but normally you just put the OWTriggerVolume on the same gameobject as the audio volume.

See [NH docs](https://nh.outerwildsmods.com/Schemas/body_schema.html#Volumes_audioVolumes) for more info.



## Other
![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/26337121/3906c790-435f-48d3-a648-bfe4ccfaddb2)

As said at the top of this page, please see the NH docs for information on the various volume types and their properties.