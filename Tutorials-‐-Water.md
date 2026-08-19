# Overview

Water is made up of 3 parts:
1. The volume has all the components that react to colliding with the water. This includes the fluid volume (for making it act like water), audio volume (for underwater ambience), and effect ruleset (for the visual underwater effect of distorting the screen)
2. The water surface. For most water this will be a plane or quad (plane has more vertices, which is good for showing waves)
3. The stencil renderer. This is an inward-facing volume that roughly matches the shape of the space you put the water in. It allows the distortion effect to function.

# Setup
show pictures of the setup here

make sure to include specific setup details like the priority and uh render queue

maybe put the note about the buoyancy here? otherwise put it in the fluid volume page

NH does the effect ruleset setup for you using the GD underwater distortion material. Only make your own if you want something different. Make sure you have surfaceSize or soiOverride set. Code is [here](https://github.com/Outer-Wilds-New-Horizons/new-horizons/blob/main/NewHorizons/Builder/Atmosphere/VolumesBuilder.cs#L56-L59)

# How it works
## The volume
This uses the standard effect volume system for the fluid and audio.

See also [the NH Docs](https://nh.outerwildsmods.com/schemas/body-schema/defs/fluidvolumeinfo/) and [the wiki page](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Volumes-%E2%80%90-Effect-volumes#fluids)

The effect ruleset assigns a material to a small inverted sphere renderer surrounding the camera (EffectRuleset > RulesetDetector > UnderwaterEffectBubbleController)

## The surface
This is a normal renderer with a normal material/shader, except it also writes to the stencil TODO

## The stencil renderer
TODO

show shader stuff or talk about it idk



show pictures of how the stencil works
