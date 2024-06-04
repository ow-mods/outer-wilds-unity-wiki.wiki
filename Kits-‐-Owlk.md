# Owlk Kit Intro
The Owlk kit is a tool to help you create and develop GhostBird (referred to by the community as Owlk) buildings and houses. The kit includes all types of walls, floors, props, and objects one can interact with, such as Artifacts, Grapple Totems, Alarm Totems, and Projector Totems. It also includes plants and foliage and smaller, more niche things like the burning slide reel holders, and the Owlks themselves.

# Interactable Objects
This kit contains many objects that can be interacted with, most of which require very specific things to be set before they can work. Most of these objects have a LightSensor component on them, with separate options to detect the Flashlight, Probe, Dream Lantern and Simple Lantern. Flashlight refers specifically to the flashlight the player uses, while Probe refers to any light produced by the scout. Dream Lantern counts both the player's Artifact as well as the Owlks' when they focus. The Simple Lantern refers to the lanterns used for the slide projectors.

**IMPORTANT NOTE:** The videos and images on this page all show the prefabs being edited. If you are using this kit, you should not directly edit the prefabs. Use them to place the object in some other area instead, like a scene or as part of a different prefab, and edit it there.

## **Alarm Totem**
![Unity_MCz8YfmuMu](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/48a36d76-f734-40b0-b400-a146d32d8753)

Simply place it down and you're done. No extra things needed. The distance and angle at which it can see the player can be changed, but changing the angle does not affect the cone visible is sim view, as seen in this video.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/a660b8b2-bb04-4fb8-85f3-1350f65e7dca

To change the size of the cone you can adjust the scale of the cone GameObject itself.

## **Code Totem**
![Unity_LQqNtbnHUn](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/15b7e602-d210-45b2-be1e-b403154fa68d)
Code Totems are simple but need a few things set up.
### The code
The code is set on the EclipseCodeController4 component (on the GameObject called Prefab_IP_CodeTotem). It consists of numbers between 0 and 7 (including both) for default configuration. If you set a number higher than 7 it will not work.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/13e48294-0708-4a9a-893e-935f2e81e1e9

If you want to change the acceptable range, simply change the nb symbols property on the RotaryDial component (situated on the children of the rings GameObject. You would have to do this for each child individually.)

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/4136610a-8540-4d93-a313-b8d6d41d5d4e

If you want more (or less) than 5 rings, you can add (or remove) however many of these children. If you're adding one, it's recommended to copy it as shown in the video below. Also change the size of the dials array on the aforementioned EclipseCodeController4 component, and make sure the individual elements are set as the correct child GameObjects.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/19842c98-ca71-406b-95f9-733e185ff289

### Symbols
If you do not want your totem to depict Lord Foog the 2st you must change the symbol.

![OuterWilds_VYtMN9utSH](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/6b07c620-4d34-45fe-b9e2-a05963f6ec40)

You should first copy the Lord Foog the 2st material and rename it. Then change the 2 images shown in the video below and apply it to the GameObject named Symbol_LordFoogThe2st. It is recommended to change this name to be what your symbol is.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/c47870ea-d57b-4276-b6ab-f2a9cbb1a976

## Eclipse Door
![Unity_5zvbYKtM2c](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/c4320198-0725-440a-8fc3-112cfcc25180)

### Starting Position

Inside the EclipseDoorController script there are 3 things you may want to change. The most common is starting rotation. This changes the starting position of the ring from 0 to 360. Anything over will loop back around. Rotation speed changes how fast the ring rotates. Angle accuracy is the margin of error within which the door will open. The higher it is, the further away from the sun the ring can stop and still open the door.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/ea08bbcd-2b3c-452c-85f3-531e7b77db33

### Locking
To lock a door you need to disable the Light_Sensor and Rotating_Ring GameObjects, and enable the Lock GameObject. Keep in mind that these only lock one face, the door will still be able to be opened from the other side unless you repeat the process for the Game Objects on the other side.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/7bd45891-f270-4470-a79e-a4f5ad090168

## Candles
![Unity_O9Ym0TmZHl](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/26d8767d-3cf6-432f-b6ac-79b3e3203cbb)

Candles have two things you might want to change: the LightSensor component, and whether the candle starts lit or not. You can find the LightSensor on the GameObject named Prefab_IP_DreamCandle_Ground. It can detect the Dream Lantern by default, but can be changed to detect other light sources, as stated above. The start lit property is on the DreamCandle component, on the same GameObject. You need to set both it and the start illuminated property on the LightSensor.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/8842651f-392b-4fc2-bf9e-692b59f09ebc

## Dream Lanterns/Artifacts 
![Unity_NWdauXErCy](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/c8e645cb-1bfd-4fb5-8895-440c21f1ef40)
All three are the same. You place them and you're done.

## Projector Totems
![Unity_5uWxuqBAiM](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/63e0df38-75a4-4e82-8a75-8cbc8f9a73bb)

### Projector settings
The first two properties on the DreamObjectProjector component control whether the totem starts lit or not, and if it can only be extinguished. An example of both of these are the "lights out" totems that start the archive sequences. They are lit at the start and can't be relit once blown out.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/8af4e871-db1f-4ccf-aaa1-fb152fa27b11

The next four arrays are for what the totem can activate and deactivate. The first one of them is for objects it turns on and off, such as bridges. The second is for any other Projector Totems that will turn off with it. An example of this is in the Endless Canyon, where the bridge inside the building will be turned off along with the lights if it is on when the lights out sequence is started. The AudioVolume array controls which AudioVolumes to enable for the lights out sequence. This part is optional. The last array controls specifically what candles and lights are toggled when the totem is used.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/95d16b2b-1be9-4bc9-bbf2-1caa6688eae6

### Projected Objects.
Objects that you want to be able to turn on and off need the DreamObjectProjection component on them. Additionally, if you want them to smoothly fade out, you can put a DitheringAnimator component on them. This script is not used on simulation view objects. For candles and lights you need to add an OWFlameController component. All of these components should be on an empty GameObject, with the objects that get toggled on and off being children to it.

## Elevators
![Unity_ZPU53LRfVN](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/46d30ee1-f125-428a-a85a-3f2f9f3ddc3c)
For the elevator, you can change the position of the LowerDestination and UpperDestination GameObjects, under ElevatorDestinations in the hierarchy. A floor has been added to make it easier to visualise where the bottom destination is. While currently untested, in theory you could have more than 2 destinations by expanding the destinations array. Just keep in mind they have to be in order from bottom to top.  
You can also change the start destination of the elevator by setting that property to the associated index of the array.

## Fuel Torch
![Unity_dYKs57BaTf](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/3691c72c-dc81-42af-93b5-c57e353cb4a0)
Another one that can just be placed and be done, but rotating some parts is an option and commonly done in the base game.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/e97d2eb0-e03e-482a-b461-ac8523880dbc

## Grapple Totem
![Unity_RjPLbHBVTi](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/7ed86c6a-56e7-4252-9972-5018fa6b3cbe)
Place and done.

## Paintings
![Unity_e50GAr3MPz](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/06762685-c772-42f0-898e-1941555fd42c)

You can change the image by changing the index property on the QuadUVMapper component.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/26f0a341-c76f-48b4-8e07-868f2d4a2de8

Here is a chart of each image and its corresponding index.

### Small
![Decal_DW_GhostPortraits_d](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/792cbed6-ee48-4229-a288-0bf1d55be3eb)

### Large
![Decal_DW_TallPictures_d](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/675296a6-9ad4-4688-8c30-4d398b6b1b42)
## Raft Docks
![Unity_euvnZM72wp](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/122db6ac-d6a9-4827-884d-0201848380bd)
Place and done, though you can set which raft, if any, you want in it to start with.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/9da27ff7-3161-4cc6-b627-27f1312f42ed

## Secret Alcove
![Unity_dhoLXEDcR1](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/32a60fec-1400-4436-b0c4-38de5032d811)

Place it and use NH to set a slide reel as child of the SlideReelSocket GameObject.

## Simple Lantern
![Unity_kDaOOwHDTt](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/3a377a91-90e5-4564-b8d6-3b38b55e1230)

## Slide Reel Shelves
![Unity_5ajxuKweUA](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/89e7fda4-d0fd-49b4-bd8b-2bd20dc2addc)
Again, use NH to parent a reel to one of the socket GameObjects.

## Vision Torch Holder
![Unity_aghw9h7m0O](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/73b4aed5-6ba9-41ac-9f34-9a7ec7fc98f3)
The default vision torch is for decoration. To make a working one, use NH to parent a staff to the staff_attach_point.

## Rafts
![Unity_N5ySPk0Fjy](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/0f572705-f8bc-4534-b00f-1e4cad60892a)

Rafts are strange and refuse to work without a sector and an alignment fluid. You can use NH to make rafts, and should, especially if you make your water using NH as well. If, however, you are making water in Unity, this is for you.
### Sector
Set the sector on the RaftController component to allow the raft to work.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/1d6a6f6f-bac1-4044-a232-e96a12ffd5aa

Here's what happens without a sector set:

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/d4afd3a9-3adf-4845-9b08-ac1f19f537bb

### Alignment Volume
Set the alignment fluid on the RaftFluidDetector component.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/fab0b2a8-2d27-4f5c-8f36-0b6209eabd91

Here's what happens without an alignment fluid set:

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/4a3bb3f2-8913-481c-b359-09c9c016de2f

## Slide Projector
![Unity_y7wVILMzkZ](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/a3a0be85-df2d-4f1f-aaaa-969e1e970ca9)

You place it and you're done. You can add lights, but they are not needed.

# Tips for making houses
The best tip for making a house is to study DLC. I often look at DLC for inspiration on how to make more interesting and detailed shapes. I even use real life homes as inspiration because there's a lot of similarities between the Owlk buildings and our own. But if you still need more tips outside of that here are some for you to use!

1. Make it REAL. These are homes not set pieces. Add clutter, boxes, paintings, tables, etc. If it's meant to be broken make the decay have form AND function. The decay needs to look believable. if a celling falls where does the rest of it go?

2. Don't be afraid to tilt objects like boxes or paintings. Adding some imperfection is done everywhere in the DLC and makes a space seem alive.

3. Location. A house isn't lowered via helicopter. Try and make your homes work around the terrain, not on top of it.

4. Add DEPTH. A box is not fun no matter how much you detail it. The front door can be pushed in, or out and other parts can be added to the sides above and below. Different roof sizes add a lot of variety and spice to a normally bland house.

5. This tip is more so for object hierarchy, but you want to keep your stuff separate and clean for easy access. Like the image shows below, objects are split into building (walls, floors, roofs, and lattices), props (tables, chairs, cups, dividers, etc), interactable (Slide projectors, code totems, projector totems, etc), lights, and cables. This is how Mobius split up their houses and it is generally recommended you do too but make sure the game objects you use for organization are at 0, 0, 0.

![image](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/c940a7c3-47b4-439b-8981-f016a49cc14f)
