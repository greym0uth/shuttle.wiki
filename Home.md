# **Tiles**
A document detailing the specifics of tiles 
* is experimental (doesn't need to happen)
### **Attributes**
### material: material
This is a variable created for ease of tile creation, a material is a preset of attributes when set it will parse through the materials attributes and apply them to the tile.
A material class imply contains all these given attributes for quick and easy deployment of tiles
### blocking: bool
This variable indicates whether a given tile will physically block movement
Ex: the base floor tile will mark this as false
### *viewBlocking: bool 
Indicates whether the given tile block line of sight
Ex: a concrete wall would mark this as true
### durability: integer
If this is greater than -1 it will become breakable it acts as a tiles health
### sounds: sounds
This object will contain a list of several sounds the tile will make such as;
Walking, moving, damaging, hitsound and other custom sounds.
### spriteSheet: image
when loading this in be sure to check dimensions are correct


### animationRanges: array[{name: string; range: array[X, Y]}]
This is an array to denotate the ranges for specific animations and their names
### 
## **Interactions**
### interactions: array[String]
If a given tile is marked interactable it will be given a array of interaction items to be populated by the dev ex: turnOn, turnOff, Unplug, etc


### Function eventFired(user, event); callback backend
This function will be called on the tile when a user chooses an interaction or another interaction of some sort occures such as a movement or a player walks on it


### Function emitSound(sound); frontend and back end
if this function is called it will emit the given sound from the tile.
