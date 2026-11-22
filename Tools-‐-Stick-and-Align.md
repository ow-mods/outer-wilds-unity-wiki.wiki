# Stick and Align Tools
The **Stick** and **Align** tools are transformation tools that when combined, make placing objects on planets or other curved surfaces much easier in Unity. You can find them here on the *top left corner* of your Unity project at the *top of your inspector* once you have any GameObject selected.

<img width="452" height="279" alt="image" src="https://github.com/user-attachments/assets/1619ac90-98ba-43c8-8c36-546f8eb71f92" />


To properly use the Stick and Align tools, you will need a GameObject to serve as a reference. Any GameObject works, but typically we would use a planet or its volumes.

You can also align the Unity Editor camera to a GameObject in a similar fashion. You can [read this page](https://github.com/ow-mods/outer-wilds-unity-wiki/wiki/Tools-%E2%80%90-Camera-Align/_edit) if you want to learn how to do so.

## How the Tools Work
### Stick
**Stick** alters the object's *position*. If you enable the **Stick** key, whatever object you have selected will *lock onto the volume's surface* when the object gets close enough to it.

### Align
**Align** alters the object's *rotation*. If you enable the **Align** key, your object's rotation will then *align to the volume's surface*, making planet detailing much less of a hassle in Unity.

## Detailing with Stick and Align
### Step 1:
Create a new GameObject.

### Step 2:
Set that object as a reference.

<img width="427" height="482" alt="image" src="https://github.com/user-attachments/assets/3ed0ecc7-9203-4851-8801-0acc9356f5c1" />

### Step 3:
Set the mode to *Radius*.

<img width="471" height="108" alt="image" src="https://github.com/user-attachments/assets/520b7251-15c1-4924-a2d5-874ab5833f74" />

### Step 4:
Toggle on the *Stick* tool and move your object toward the reference object until it locks onto its surface.

<img width="567" height="309" alt="ezgif-3e6080b9e096dde5" src="https://github.com/user-attachments/assets/ab721d56-48d3-4760-82d9-1b76ad5377e4" />

### Step 5:
Make sure *Stick* is still enabled and toggle on the *Align* tool. This will allow you to move your object along the surface of a sphere or planet.

<img width="563" height="305" alt="ezgif-30ab9aacb4679275" src="https://github.com/user-attachments/assets/1a2497d7-6bf6-4ead-af9b-3b23560fcc4b" />


## Video Tutorial
[See a video](https://www.youtube.com/watch?v=n9G7rHHhHGk&t=665s) on how Stick and Align are used to place objects onto planets in Unity as well as other helpful tidbits.