# Components
A puzzle consist of at least one activator and one action object. 
There can be multiple of both. 
### Activator
An activator is what the player interacts with to make something happen.
Example:

**The player stands on a pressure plate**, a door opens.

### Action Object
A puzzle action is what happens when a player interacts with an activator. 
Example:

The player stands on a pressure plate, **a door opens**.

# How to make a puzzle
## Activator


### Pressure plate
Pressure plate has a prefab. If you want the pressure plate to have a timer enable it in the inspector and change the timer variable to the desired number. 

If the prefab is unavailable:
1. Drag the script on a gameobject with a sprite. 
2. Change the collider to a trigger. 


### Zone
1. Drag the script to a gameobject. 
2. Add a collider 2D of choice and make it a trigger. 
3. Write the tag you want it to be activated by. 

## Action Object
The action object needs the Activator scripts it wants to activate from in an array, so drag the activator objects to the array to add them. 

### Open
If the Door prefab can't be used:
1. Drag the script to a gameobject with a sprite. 
2. Add a collider 2D of your choice. 
3. Add the relevant Animation Controller to the Animator component. 
4. Add the activator(s) you want it to activate from. 