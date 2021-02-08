Adds missing features from crafttweaker itself.

## IPlayer Expansion
You can call these methods on an IPlayer instance.
Methods | Description
--- | --- 
void addExperience(int amount) | adds experiece points, instead of levels
void removeExperience(int amount) | removes experience points
int getTotalXP()  | returns total XP amount the player has

ZenGetter | Return Type | Description
--- | --- | ---
bedLocation | IBlockPos | Check if the return value is null before using!

## IWorld Expansion
Methods | Description
--- | --- 
void setOrCreateGameRule(String key, String value) | For more gamerule operations please install CraftTweaker Utils, this is just a missing feature from it

## IEntityLivingBase Expansion
Methods | Description
--- | ---
IPotionEffect[] getAllPotionEffects() | Get a list of all active potion effects of an IEntityLivingBase object