# Purpose

Proxy shadows render farther away (1200m) compared to normal shadows (300m) for directional lights (the sun). In exchange, these shadows are lower quality and cost some performance.

Generally, you want to put proxy shadows on proxy (lower resolution) meshes. I good candidate is ones you already use for SectorProxy. If it wasn't obviously, less meshes and less triangles is better, so it's good to be selective. Batching probably helps here, but I haven't tried it.

# Usage

<img width="400" height="308" alt="image" src="https://github.com/user-attachments/assets/fe3ba991-4e67-40be-9137-c30bf457a5b3" />

Place the component next to your renderer.

You can also put a ProxyShadowCasterGroup on a parent GameObject and it will apply to all children.

> [!WARNING]
> Proxy shadow casters do NOT respect sector culling. They will cast shadows even if the Renderer is disabled. Keep this in when optimizing.