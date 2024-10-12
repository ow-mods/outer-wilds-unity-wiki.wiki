# Background Info

Note : This is my first tutorial, it will be most likely missing out on info you want since I'm not sure of your skill level ([xkcd 2501](https://xkcd.com/2501/)) A more reliable option would just be the [donut tutorial](https://www.youtube.com/watch?v=B0J27sf9N1Y&list=PLjEaoINr3zgEPv5y--4MKpciLaoQYZB1Z). Also this tutorial is based on 4.2 but 4.0 or above is fine

## Terminology
- Scene - The main big window that shows the large gray grid and all of your models.
- Vertex/Vertices - A point in space. These are the most basic components of a mesh.
- Edge - A line connecting two Vertices.
- Face - A polygon connecting three or more Edges.
- Normal - A vector pointing perpendicular outwards from its associated geometry.

The majority of projects won't require custom models, as New Horizons and the Unity assets repository can handle a lot of stuff. However, sometimes you may need a detailed planet or a custom item model. If you don't know how to 3D model yourself, this means you'll need a 3D modeler to do it for you. But if you can't find a 3D modeler or you wish to work alone, you will need to learn how to create custom models yourself. Many programs exist that are excellent for this, like Maya, Houdini, and ZBrush. These cost money however, and generally most people don't want to spend money on making a mod.

A great option, however, is Blender. It's free, relatively easy to learn, and has all of the tools that you need for custom models. While it may appear scary at first, its much more intuitive compared to other software options.

## Installation
Blender can be installed either through their main website ([Blender Website](https://www.blender.org/download/)) or, if you wish to have it automatically update for you, it can be installed with Steam ([Steam Download](https://store.steampowered.com/app/365670/Blender/)). Note that when Steam updates the app it will uninstall all your addons and reset your preferences.

If you installed it through Steam, you may find it annoying that Blender opens Steam before running. There is a way to turn this off, but doing so will not count time spent on Blender towards your displayed playtime on Steam. 

To stop Steam from opening, find Blender in your Steam library and click the gear icon on the right, then under "Manage" there should be an option to "Browse local files". Click that and find the file called `blender-launcher.exe`, then- if you're on Windows- right click it and either pin it to your taskbar or pin it to Start. If you're using Mac you can just put the file somewhere easily accessible. You can now use this file to directly open Blender, which will stop Steam from opening and will still auto-update the app.

## Startup
Upon opening Blender, you will be greeted with a splash screen. You can simply click off of this to close it and continue to the project. In the future it should show your recent projects on the splash screen as a quick way to get back to work.

The default project that is opened on startup consists of 3 things: a default cube (the one in all of the memes), a camera, and a light. Only the cube is important right now.

## Basic Camera Controls
While modeling is important, it's also important to be able to see your model. Here are the basic controls for moving the camera:

- `Middle Mouse` _(drag)_ - Rotates the camera
- `Shift + Middle Mouse` _(drag)_ - Pans the camera
- `Scroll Wheel` - Zooms the camera in/out
  - You can also use `Ctrl + Middle Mouse` _(drag)_

These are some more advanced ones, but are still very useful:
- `Alt + Middle Mouse` _(click)_ - Re-centers the camera
- `Alt + Middle Mouse` _(fast drag)_ - Rotates isometric view
  - Isometric view removes all of the depth in the scene
  - This will rotate the view to a different axis (XYZ) depending on which way you move the mouse
  - You can also do this by clicking the different axes shown on the top right corner of the scene
  - Rotate the camera to exit this
- `Numpad Period` - Re-center the camera on the selected object
  - If you don't have a number pad, you can do this by using _View_ > _Frame Selected_
- `Shift + Backtick` - Enters free-cam
  - The controls for free-cam are shown at the bottom of the Blender window

## Basic Selection Controls
Selecting an object in the scene lets you make changes to it. You can do this by doing any of the following:

- `Left Click` _(on object)_ - Select an object
  - If you keep the cursor still and continue clicking, it will cycle through all of the objects overlapping the one currently selected
- `Shift + Left Click` _(on object)_ - Select another object
  - If you do this on an object that is already selected, it will deselect it
- `A` - Select all objects
- `Alt + A` - Deselect all objects
- `Left Click + Drag` - Selects an area
  - The type of selection area can be changed by pressing W (the default is Select Box)
- `C` - Enable circle selection
  - Holding left click in this mode will select everything that passes inside of the circle
  - Scroll wheel changes the size of the circle
  - Right click to exit

You can also select objects in the Outliner, which is normally shown on the top right of the Blender window and will look like a list of orange icons. The controls differ slightly for this window:

- `Left Click` - Select an object
- `Ctrl + Left Click` - Select another object
- `Shift + Left Click` - Select a range of objects
  - Starts at the last selected object, then goes down/up and ends on the object you selected
- `Left Click + Drag` - Selects an area
  - This is only box select

## Basic Transform Controls
This covers the main methods of manipulating objects or geometry in the scene. Make sure you have something selected before doing this. You can press `Escape` or `Right Click` to cancel any of these.

- `G` - Move
- `R` - Rotate
- `S` - Scale

After pressing one of those, you can also press the button of an axis (`X`, `Y`, `Z`) to constrict the transformation to that axis only.

Additionally, you can do `Shift + Axis` to transform the object on every axis _except_ the one specified.

For example, I could do `G` and then  `Z` to move my object up or down, or I could do `S` and then `Shift + X` to only scale my object on the `Y` and `Z` axes.

## Object Creation/Deletion

To delete an object, first select it, then press `X` or `Delete` (`Backspace` will not work).

To create a new object, press `Shift + A`, then expand the _Mesh_ section and click one of the options. Clicking _Cube_ will create another default cube.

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

## Rendering
Upon opening Blender, you will be greeted with a splash screen which you can click off to remove and your default starting file, before you start freaking out at all the possible choices you can make, click on _Edit_ on the top left of your screen, click _Preferences_ > _System_, If you have a powerful GPU then it should be the only one selected, if your CPU can keep up though have both selected, selecting your render option should go as below
- Cuda: Non RTX Nvida GPUs
- OpitX: RTX Nvida GPUs
- HIP: AMD GPUs
- OneAPI: Intel GPUs

Don't Worry about Add-ons for now they won't be needed and can confuse you at this moment. However you can still get them in _Get Extensions_, the ones I use is LoopTools and F2, you can also get Node Wrangler but I've never needed it. Go back to your default screen and select the Cube by clicking on it and then deleting it with _X_ or _Delete_