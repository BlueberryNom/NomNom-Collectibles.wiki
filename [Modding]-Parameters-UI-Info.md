##  <ins>Collection UI Configuration Parameters<ins>

### **```"Categories"```**
Array of items.

Contains all the items and associated information for configuring collections.

- ```"CategoryName":``` Name of the collection set you want to use in the ui. Creates the category for the collection.
- ```"SetName":``` Name of the sub-category in the collection. (Usually used to set rarity's). 
- ```"SetGhostIcon":``` Creates the icon used in the interface (this is hardcoded and SHOULD NOT BE TOUCHED.)
- ```"MaxTurnInCount":``` Controls the number of times a player can collect rewards for a completed set collection.
- ```"ClassNames":``` Classname of the items used in the set collection.

##  <ins>Rewards UI Configuration Parameters<ins>

### **```"RewardSets"```**
Array of items.

Contains all the items and associated information for collection rewards.

- ```"SetName":``` Name of the "sub-category". This should match the same name used in the collectionconfig under "SetName".
- ```"ClassName":``` Classname of the item you want to reward the player.
- ```"ItemQuantity":``` Integer. From 0 to 100 will be the percentage of the quantity of the item (mag, liquid, ammo, etc). -1 will default to 100%
- ```"ItemAmount":``` Sets the amount of items that spawn.