[video tutorial reference](https://www.youtube.com/watch?v=n9G7rHHhHGk&t=464s)

[NH docs](https://nh.outerwildsmods.com/schemas/body-schema/defs/ambientlightmodule/)

---

Ambient Light is a special kind of point light that is used to add color to planets in the absence of any other light (like the sun).

It is affected by occlusion, so SSAO post processing and materials with occlusion textures will darken it.

# Component

<img width="390" height="468" alt="image" src="https://github.com/user-attachments/assets/c419bb86-ad1d-4183-81dd-c21255d64773" />

To get the extra controls (at the bottom), put a cookie texture on a point light.

Check NH docs for more info.

## Gizmos

<img width="596" height="514" alt="image" src="https://github.com/user-attachments/assets/09ff3a25-079f-44b1-9425-da2d9b9e8de2" />

There are handles for the inner and outer radius of the light that you can drag.

# Texture

<img width="256" height="256" alt="Ocean_GD_AmbientLightLookup" src="https://github.com/user-attachments/assets/1ffd5a3a-3b39-4a7d-85cf-7cc1631a9061" />

Above is the 128x128 ambient light for Giant's Deep.

The x axis is angle between surface and sun i.e. "time of day" (left is unused, middle is facing towards sun, right is facing away from sun). You can see how it's darker on the night side because less light gets there.

The y axis is angle between surface and light (bottom is facing towards light, middle is perpendicular to the light, top is facing away from light). If you put an ambient light at the center of your planet, the floor will be the top, the wall will be the middle, and the ceiling will be the bottom. You can use this to approximate sky lighting (atmosphere color on the top for floors) and bounce lighting from the floor (floor color on the bottom for ceilings).

The entire left half of the texture is unused. I'm not sure why they did it this way.

> [!IMPORTANT]
> When importing the texture, set `Texture Shape` to `Cube` and `Mapping` to `Cylindrical`.

> [!IMPORTANT]
> Uncheck `Advanced > Generate Mip Maps` to prevent weird pixelated edges.