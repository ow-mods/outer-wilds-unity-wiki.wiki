[video tutorial reference](https://www.youtube.com/watch?v=n9G7rHHhHGk&t=264s)

---

# Texture 

<img width="256" height="256" alt="Terrain_CO_Ice_BRDF" src="https://github.com/user-attachments/assets/a5206df6-286a-4e8a-94a4-010b46cd4a1c" />

Above is a BRDF texture for the comet. The video goes over what parts of the texture correspond to what in an intuitive way, but I will briefly reiterate here.

The x axis is the angle between the surface and the camera.

The y axis is the angle between the surface and the light.

The entire left half of the texture is unused. I'm not sure why they did it this way.

> [!IMPORTANT]
> Make sure `Advanced > Read/Write Enabled` is checked