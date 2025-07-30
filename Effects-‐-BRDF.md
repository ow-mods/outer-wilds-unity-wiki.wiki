[video tutorial reference](https://www.youtube.com/watch?v=n9G7rHHhHGk&t=264s)

---

# Texture 

<img width="256" height="256" alt="Terrain_CO_Ice_BRDF" src="https://github.com/user-attachments/assets/a5206df6-286a-4e8a-94a4-010b46cd4a1c" />

Above is the 128x128 BRDF texture for the comet. The video goes over what parts of the texture correspond to what in an intuitive way, but I will briefly reiterate here.

The x axis is the angle between the surface and the camera (left is behind camera, middle is perpendicular, right is towards camera).

The y axis is the angle between the surface and the light (left is towards light, middle is perpendicular, right is away from light).

The entire left half of the texture is unused because you can't see stuff facing away from the camera. I'm not sure why they did it this way.

> [!IMPORTANT]
> Make sure `Advanced > Read/Write Enabled` is checked

> [!IMPORTANT]
> The texture size needs to be 128x128 so it is the same size as the base game BRDF textures (although I guess you could also resize all of the base game ones too)

# Usage

<img width="396" height="161" alt="image" src="https://github.com/user-attachments/assets/4644dca7-5562-464b-92a5-64857f588336" />

In the BRDF folder, there is a registry. You assign the texture and specular color there and click the reload button there. You can also use `Visuals > Reload BRDFs` at the top.

<img width="401" height="85" alt="image" src="https://github.com/user-attachments/assets/e588460e-7661-4ec2-ac3b-348d487e0dc8" />

To actually use this registry, add the BRDF Manager component to any GameObject and assign the registry there before reloading. This GameObject can be also be loaded in game via a prefab to apply your BRDFs to the game.