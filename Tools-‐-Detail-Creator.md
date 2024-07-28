The Detail Creator is a tool that lets you spawn a large number of prefabs randomly in an area quickly and easily.

# Setup
To open the Detail Creator, navigate to the dropdown labeled `Tools` at the top of your Unity project, then click the option called `Detail Creator`. This should bring up a window that you can drag around and attach to any existing windows.

<kbd>
   <img src="https://github.com/user-attachments/assets/f625ea52-9482-489e-9f5f-11110b8ce2b8" width=450>
</kbd>

# Using the Detail Creator
It may seem a bit confusing at first, but this will go over all of its functions. You can also see tooltips for all of the settings in Unity by hovering your cursor over the setting names.

## Target Transform
Before accessing the rest of the settings, the first thing you need to do is set a target transform.

The target transform serves as the tool's location in the scene, and any prefabs that are generated will generate as children to this object. You probably will want to make a new empty GameObject to use as the target transform. Drag the object you want to use into the `Target Transform` field of the tool, which will expand the rest of the options the tool offers.

## Amount
Specifies the amount of prefabs that can spawn when generating. It will choose a random value between the minimum and maximum values you set.

## Spawn Area Type
Specifies the shape of the spawn area, which can either be a cylinder or a box. You can change the dimensions of these areas by adjusting the values underneath this setting.

<kbd>
   <img src="https://github.com/user-attachments/assets/4d2e34df-217f-480d-922b-40aa045dada2" width=300>
</kbd>
<kbd>
   <img src="https://github.com/user-attachments/assets/42d42e74-932e-43eb-bd15-ea8d71a3516a" width=300>
</kbd>

## Hide Spawn Area
Disables the spawn area outline when the target transform is not selected. Useful when the area outline is cluttering up your screen, as turning off gizmos does not affect the outline.

## Remove Floating Prefabs
Removes any prefabs that may be floating after generation.

<kbd>
   <img src="https://github.com/user-attachments/assets/c41001e1-65e1-4653-b7ed-4c52ad124160" width=300>
</kbd>
<kbd>
   <img src="https://github.com/user-attachments/assets/18c3c467-ba11-4c67-8a8b-ec39d9937a17" width=300>
</kbd>

_Image 1: Disabled - Image 2: Enabled_

When generating, the tool will attempt to snap the prefabs down to the nearest collider (this can be disabled by giving the spawn area no height). If any prefabs are unable to snap to a collider, they will be left floating, which may be an undesired outcome.

## Prevent Overlap

Specifies whether the tool should try to avoid overlapping prefabs on top of each other when generating.

<kbd>
   <img src="https://github.com/user-attachments/assets/171141f2-42ec-4e62-b091-9c9f74d399b9" width=300>
</kbd>
<kbd>
   <img src="https://github.com/user-attachments/assets/686e4970-b35a-4995-9888-90aed2056265" width=300>
</kbd>

_Image 1: Disabled - Image 2: Enabled_

This works by moving each prefab away from other prefabs that are close to it, resulting in a more spread-out generation. This is not 100% effective, as it may not help or make many changes.

### - Minimum Distance -
When moving, prefabs will check for any other prefabs that are closer than this distance.

### - Correction -
The distance to move when moving away from other prefabs.

### - Iterations -
Since moving one prefab may bring it too close to another prefab, this will repeat the process the specified number of times to try to fix any imperfections.

## Allow Prefab Stacking
Allows prefabs to stack on top of each other when generating together. Does not affect previously generated prefabs.

###### TODO: Finish the documentation