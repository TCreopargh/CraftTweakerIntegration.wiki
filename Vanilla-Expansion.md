Adds missing features from crafttweaker itself.

## IPlayer Expansion
You can call these methods on an IPlayer instance.
Methods | Description
--- | --- 
void addExperience(int amount) | adds experiece points, instead of levels
void removeExperience(int amount) | removes experience points
int getTotalXP()  | returns total XP amount the player has
void playSound(IPlayer player, String soundResourceLocation, float volume, float pitch) | Note: Client and server players have different behaviors. For more info see how forge handles sound events. Check for whether the world is remote to determine what side it is on. 

## IWorld Expansion
Methods | Description
--- | --- 
void setOrCreateGameRule(String key, String value) | For more gamerule operations please install CraftTweaker Utils, this is just a missing feature from it
void playSound(IWorld world, String soundResourceLocation, String soundCategory, Position3f location, float volume, float pitch, @Optional boolean distanceDelay) | 


## IItemStack Expansion
Methods | Description
--- | ---
IData asData(IItemStack itemStack) (Also a ZenCaster) | Serializes an ItemStack into its NBT form
IItemStack fromData(IData data) | Deserialize from NBT
boolean isEnergyStorage(IItemStack itemStack) | Returns true if the itemstack is capable of storing energy

ZenGetter | Return Type | Description
--- | --- | ---
energy | IEnergyStorage | Get an IEnergyStorage instance from the item stack. Will produce an error if the item is not an energy container.