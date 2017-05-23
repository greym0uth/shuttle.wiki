# **Tiles**
A document detailing the specifics of tiles 
* is experimental (doesn't need to happen)
### **Attributes**
### material: Material
This is a variable created for ease of tile creation, a material is a preset of attributes when set it will parse through the attributes of the material and apply them to the tile.
A material class simply contains all these given attributes for quick and easy deployment of tiles
### blocking: bool
This variable indicates whether a given tile will physically block movement
Ex: the base floor tile will mark this as false
### *viewBlocking: bool 
Indicates whether the given tile block line of sight
Ex: a concrete wall would mark this as true
### durability: integer
If this is greater than -1 it will become breakable it acts as a tiles health
### Sounds = Sounds
This object will contain a list of several sounds the tile will make such as;
Walking, moving, damaging, hitsound and other custom sounds.
## **Interactions**
### Interactions: Array[String]
If a given tile is marked interactable it will be given an array of interaction items to be populated by the dev ex: turnOn, turnOff, Unplug, etc


### Function EventFired(User, event); callback
This function will be called on the tile when a user chooses an interaction or another interaction of some sort occurs such as a movement or a player walks on it


### Function EmitSound(sound);
if this function is called it will emit the given sound from the tile.