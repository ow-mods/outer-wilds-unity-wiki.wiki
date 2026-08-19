# Overview

Water is made up of 3 parts:
1. The volume has all the components that react to colliding with the water. This includes the fluid volume (for making it act like water), audio volume (for underwater ambience), and effect ruleset (for the visual underwater effect of distorting the screen)
2. The water surface. For most water this will be a plane or quad (plane has more vertices, which is good for showing waves)
3. The stencil renderer. This is an inward-facing volume that roughly matches the shape of the space you put the water in. It allows the distortion effect to function.

# How it works
TODO