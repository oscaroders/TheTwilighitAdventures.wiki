# Components
A puzzle consist of at least one activator and one puzzle action. 
There can be multiple of both. 
### Activator
An activator is what the player interacts with to make something happen.
Example:

**The player stands on a pressure plate**, a door opens.

### Puzzle Action
A puzzle action is what happens when a player interacts with an activator. 
Example:

The player stands on a pressure plate, **a door opens**.

# How to make a puzzle
## Activator


### Pressure plate
Pressure plate has a prefab which only requires you to add the objects with puzzle actions you want it to affect. If you want the pressure plate to have a timer enable it in the inspector and change the timer variable to the desired number. 

If the prefab is unavailable:
1. Drag the script on a gameobject with a sprite. 
2. Change the collider to a trigger. 


### Zone
1. Drag the script to a gameobject. 
2. Add a collider 2D of choice and make it a trigger. 
3. Write the tag you want it to be activated by. 

## Puzzle Action
### Open
If the Door prefab can't be used:
1. Drag the script to a gameobject with a sprite. 
2. Add a collider 2D of your choice. 
3. Add the relevant Animation Controller to the Animator component. 