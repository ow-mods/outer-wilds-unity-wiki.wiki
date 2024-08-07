# Background Info

Note : This is my first tutorial, it will be most likely missing out on info you want since I'm not sure of your skill level ([xkcd 2501](https://xkcd.com/2501/)) A more reliable option would just be the [donut tutorial](https://www.youtube.com/watch?v=B0J27sf9N1Y&list=PLjEaoINr3zgEPv5y--4MKpciLaoQYZB1Z). Also this tutorial is based on 4.2 but 4.0 or above is fine

## Terminology
- Vertex/Vertices - A point in space
- Edge - A line connecting two Vertices
- Face - A polygon connecting two or more Edges
- Normal - A vector pointing perpendicular outwards from its associated geometry

While the majority of projects won't require anything custom since New Horizons or the Kits in the Unity-Assets repo, Sometimes you'll be needing planets with caves, custom items, etc. This will lead to needing a modeler to assist you, but if Etherpod finally snaps, you wish to work alone, or whatever reason you will need to learn any sort of 3D software, while stuff like Houdini, Maya, and ZBrush exist they are better suited for different purposes and also cost money yuck!!!

A great option however is Blender, it's free, easy to learn, and has everything possible that you would want, neatly sorted into its own sections. While it looks scary at first to everyone who looks at it, its much more intuitive compared to other software. You can imagine it like Python compared to C#

## Installation
You can either download any version of Blender on their official website here ([Blender Website](https://www.blender.org/download/)) or if you wish to have it automatically update for you can install it on steam ([Steam Download](https://store.steampowered.com/app/365670/Blender/)) however on updating it will uninstall all your addons and reset your preferences.

If you installed it through Steam, you may find it annoying that Blender opens Steam before running. To disable this, find Blender in your Steam library and click the gear icon on the right, then under "Manage" there should be an option to "Browse local files". Click that and find the file called `blender-launcher.exe`, then right click it and either pin it to your taskbar or pin it to Start. You can use this to open Blender now, which will skip opening Steam and still auto-update, but doing it this way won't count towards your playtime on Steam.

## Startup
Upon opening blender you will be greeted with a slash screen which you can click off to remove and your default starting file, before you start freaking out at all the possible choices you can make, click on _Edit_ on the top left of your screen, click _Preferences_ > _System_, If you have a powerful GPU then it should be the only one selected, if your CPU can keep up though have both selected, selecting your render option should go as below
- Cuda: Non RTX Nvida GPUs
- OpitX: RTX Nvida GPUs
- HIP: AMD GPUs
- OneAPI: Intel GPUs

Don't Worry about Add-ons for now they won't be needed and can confuse you at this moment. However you can still get them in _Get Extensions_, the ones I use is LoopTools and F2, you can also get Node Wrangler but I've never needed it. Go back to your default screen and select the Cube by clicking on it and then deleting it with _X_ or _Delete_

## UI Layout
![blender ui](https://github.com/user-attachments/assets/e8726540-1f0f-440d-80a0-b0fdcab9bd0d)

A Few things not mentioned in the image are
- _Left-Clicking_ the points on the Orbit makes you view from that axis in Orthographic Mod
- Holding _Middle-click_ allows you to orbit the camera without having to hold the Orbit
- You can hide objects from View by clicking the Eye besides them in the hierarchy menu and hide them in the render by clicking the camera
- _Right-clicking_ in the Viewport brings up the Context Panel 
- Pressing _N_ or _Left-Clicking_ on the Arrow on the left of the hierarchy menu brings up yet another menu
- The small middle panel on the top allows you the edit the reference frame of your transforms, toggle Proportional Editing, or Vertex snapping

# Workspace Explanations
This section is to introduce the different sections of Blender, although this won't go over every part such as Compositing or Animation

## Layout
The Layout workspace functions as a homepage for Blender. You can select objects to move, rotate, or scale them by using the tools on the left or changing your selected object's values in the Properties menu in the Object tab. Other tabs in this menu allow you to add modifiers, physics, constraints, etc.

## Modeling
The Modeling workspace is used when you wish to directly modify the shape and topology of your model. Your Toolbar contains an array of tools which you can hover your mouse over to read their descriptions. You can select them by _Left-clicking_ them, selecting the _Vertices_, _Edges_, or _Faces_ you wish to edit, and then holding _Left-Click_ on the gizmo shown. You can hold _Left-Click_ on any tool selection that has a small gray arrow in the bottom-right of their box allowing you to select different versions of their tool like Extrude Along Normals on the Extrude Tool. Each Tool also contain their own settings which can be modified in the top-left of your screen to have your settings persist, or if you wish to apply it once, you can use the tool on your selection and modify your actions in a menu in the bottom-left

## Sculpting
The Sculpting workspace is used similar to the Modeling tab, however sculpting is used more for non rigid models such as a person's face or to make the shape of something like the volume a mountain range would take up. Other differences include being able to switch between the brush adding or subtracting volume, a massive variety of options in your Toolbar, Brush settings can be found in the top-left or in the Properties menu in the Tool tab. Another thing to mention is you need a lot of geometry or Dynatop which automatically subdivides your model in order to properly sculpt your model