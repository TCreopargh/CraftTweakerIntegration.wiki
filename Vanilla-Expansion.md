Adds missing features from crafttweaker itself.

## IPlayer Expansion
You can call these methods on an IPlayer instance.
Methods | Description
--- | --- 
void addExperience(int amount) | adds experiece points, instead of levels
void removeExperience(int amount) | removes experience points
int getTotalXP()  | returns total XP amount the player has
IBlockPos getBedLocation() | Check if the return value is null before using!