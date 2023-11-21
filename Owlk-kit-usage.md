# Owlk Kit Intro
The Owlk kit is a tool to help you create and develop Ghost Bird, or better known as Owlk, buildings and houses. The kit includes all types of walls, floors, props, and objects one can interact with like Artifacts, Grapple Totems, Alarm Totems, and Projector Totems not to include the plants and foliage also in the kit. This kit also includes smaller more nesh things like the Owlks themselves and the burning slide reel holders.

# Interactable Objects
This kit contains many objects one can interact with most of which require very specific things to be set before they can work. Do know most of these objects have a Light Sensor component on them with for options being Flashlight, Probe, Dream Lantern and Simple Lantern. If a box is checked, it will be able to detect those objects. Flashlight refers specifically to the flashlight the player uses. Probe is the scout with any light it produces. Dream Lantern is the Artifact which can be both the player AND the Owlk's when they focus. The Simple Lantern refers to the lanterns used for the slide projectors.

**IMPORTANT NOTE:** In the videos and images shown on this page, all of them are inside the prefab. If you are using this kit, you should not directly edit the prefabs and instead place the prefab in some other area, like a different prefab, and edit it there.

## **Alarm Totem**
![Unity_MCz8YfmuMu](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/48a36d76-f734-40b0-b400-a146d32d8753)

Simply place down and done. No extra things needed. Distance and angle can be changed but it does not change the Sim angle view as seen in this video.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/a660b8b2-bb04-4fb8-85f3-1350f65e7dca

To change the vison size you can scale the size of it to make the scale fit your needs.

## **Code Totem**
![Unity_LQqNtbnHUn](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/15b7e602-d210-45b2-be1e-b403154fa68d)
Code Totems are simple but need a few things set up.
### The code
The code is set in Prefab_IP_CodeTotem. This can be any number between 0 and 7 for default configuration. If you set a number higher than 7 it will not work.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/13e48294-0708-4a9a-893e-935f2e81e1e9

If you want to change the amount simply change the NB symbol field on the Rotary Dile Script in the Ring[number] game object.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/4136610a-8540-4d93-a313-b8d6d41d5d4e

If you want more than 5 rings (or less) than simply add (or remove) a game object under the Rings game object. If adding it is recommended to copy it as shown in the video below. Do know that moving it is necessary because the down gear uses the position of the gear above and below to determine if it should play the failure animation. if it is on the same position than it will always fail however the gear will go to the correct ring and rotate it.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/19842c98-ca71-406b-95f9-733e185ff289

### Symbols
If you do not want your code to depict Lord Foog the 2st you must change the symbol

![OuterWilds_VYtMN9utSH](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/6b07c620-4d34-45fe-b9e2-a05963f6ec40)

You should first copy the Lord Foog the 2st material and rename it. Then change the 2 images shown in the video below and apply it the game object named Lord Floog the 2st. It is recommended to change this name to be what your symbol is.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/c47870ea-d57b-4276-b6ab-f2a9cbb1a976

## Eclipse Door
![Unity_5zvbYKtM2c](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/c4320198-0725-440a-8fc3-112cfcc25180)

### Starting Position

Inside the Eclipse Door Controller script there are 3 things you may want to change. The most common is Starting rotation. This changes the starting position of the door from 0 to 360. anything over will loop back around. Rotation speed changes how fast the Eclipse Door Rotating Ring or "shlobby nobby" as John calls it rotates. Angle accuracy is the angle to which it will open. The higher it is the further away from the sun it can be before opening.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/ea08bbcd-2b3c-452c-85f3-531e7b77db33

### Locking
To lock a door, you need to enable and disable a few objects.
You need to disable the light sensor and rotating plate and enable the lock. These only locks that face with the other able to be opened.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/7bd45891-f270-4470-a79e-a4f5ad090168

## Candles
![Unity_O9Ym0TmZHl](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/26d8767d-3cf6-432f-b6ac-79b3e3203cbb)

Candles have 2 thing you'd care to change, the light senser and if it starts lit or not. The light senser is on the base game object of Prefab_IP_DreamCandle_Ground. It can detect Dream Lantern by default and can be changed to detect more. The starting lit is also on the same thing and you need to set Start Illuminated and Start Lit.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/8842651f-392b-4fc2-bf9e-692b59f09ebc

## Dream Lanterns
![Unity_NWdauXErCy](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/c8e645cb-1bfd-4fb5-8895-440c21f1ef40)
All 3 are the same. You place them and you are done.

## Projector Totems
![Unity_5uWxuqBAiM](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/63e0df38-75a4-4e82-8a75-8cbc8f9a73bb)

### Projector settings
The first 2 things are for if the totem starts lit or not and if it can only be extinguished. An example of both of these are the "Lights Out" Totems where they are lit at the start and can't be lit up again once blown out.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/8af4e871-db1f-4ccf-aaa1-fb152fa27b11

The next 4 are for what the totem can and cannot activate. The first one is for what objects turns it on or off. The 2ed is for other Projector Totems will turn off. An example of this is for the 3rd Dream Zone the Endless Canyon where the bridge that leads to the Archive will be turned off if it is on when the Lights Out sequence starts. The audio volume controls the audio volume for when the Lights Out sequence is triggers (makes them scream) this is not needed. The last one is what candles and lights are disabled when it is triggered.

https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/95d16b2b-1be9-4bc9-bbf2-1caa6688eae6

### Projected Objects.
Objects that you want to turn off need the Dream Object Projection script on them. If you want them to fade out, you use the Dithering Animator script. This script is not used on the simulation view objects. For any lights you need the OW Flame Controller script. All of these scripts should be on an empty game object with the objects that get turned off with the children being parented to it.

## Elevators
![Unity_ZPU53LRfVN](https://github.com/ow-mods/outer-wilds-unity-wiki/assets/100093626/46d30ee1-f125-428a-a85a-3f2f9f3ddc3c)
All you need to change for the elevator is the starting destination and the position of LowerDestination or UpperDestination in ElevatorDestinations. The upper changes how heigh it is and the lower changes how low it is. A floor prefab as been added to know where the bottom most destination is. While currently untested in theory you could have more than 2 destinations.