## Win conditions
At the end of the room there will be a [Zone](https://github.com/oscaroders/TheTwilighitAdventures/wiki/Puzzles#zone) activator in both worlds. Both characters need to stand in their respective Zone to either end the level or pan the camera to the next room. 

To make the object that handles this you need to:
1. Make an empty gameobject and add the EndOfRoom script.
2. Make two [Zone](https://github.com/oscaroders/TheTwilighitAdventures/wiki/Puzzles#zone) activator gameobjects as children to the EndOfRoom gameobject. 
3. Add the activators from both Zones to EndOfRoom component. 

## Lose conditions
If you fall out of bounds the level as well as the charactrers gets resetted. 

To make the out of bounds:
1. Make as many [Zone](https://github.com/oscaroders/TheTwilighitAdventures/wiki/Puzzles#zone) gameobjects as you have pits in the map. 
2. Add the OutOfBounds script. 
3. Add the characters transform. 
4. Make two empty gameobjects and use their transforms as the spawnpoints for Eve and Dodo(this makes it easy to change the spawnpoints when editing the level). 

