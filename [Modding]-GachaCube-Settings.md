
<img width="1000" height="500" alt="NomNomGachaPromoCover - Steam" src="https://github.com/user-attachments/assets/8bf3ae5c-3c1e-4198-a332-3df611f8d2e1" />

### <ins>File Information<ins>

In the mod folder you should see "NomNom_Collectibles" Gacha Cube file. This file contains all the info you would need to config the gacha cubes. 

    @NomNom Collectibles\Files\NomNom Gacha Cube 

What is a gacha cube? It's essentially an item that allows a player to open and receive items from a pre-determined loot table. Each cube corrsponds to collectibles in their respective category with a 5 Tier Rarity Drop Chance: Common, Uncommon, Rare, Epic, Legendary. Keep in mind, these are defaulted into the mod so their isnt anything you need to do to get cubes working, however, if you wanted to set up your own rarity/ sub category system than you can do so as well.

### <ins>Parameters<ins>
Before you can configure the files, you need to learn the key terms and parameters of the gacha system. ---->[Parameters]([Modding]-GachaCube-Parameters)

### <ins>Total Relevant Chance<ins>
The formula used to dictate the drop chance of the loot table within the gacha cube. What is Total Relevant Chance? Refers to the probability of a specific item dropping from a loot table. This chance is than calculated by dividing an item's specific drop chance (likelihood) by the total drop chance of all possible items in a loot table.

Example:
Loot Pool A: 50%
Loot Pool B: 75%
Loot Pool C: 25%
Total Relevant Chance Hit is: 150%. The random value is then generated within [0, 150].

The cumulative ranges for selection become:
Loot Pool A: 0-50
Loot Pool B: 51-125
Loot Pool C: 126-150 
Using Total Relevant Chance ensures proper randomization regardless of whether "Total Drop Chance" is above or below 100%. 

### <ins>Types Of Configs<ins>
There are 3 configs listed in the folder: boosterbox, pack, and the gacha cube. All 3 configs are plug and play and are set up to work the instant you install the mod. However, should you want to change properties involving said items below are some links to each section that will give a more in depth explantation.

- [BoosterBox_Config.json]([Modding]-BoosterBox-Config-Settings)
- [BoosterPack_Config.json]([Modding]-BoosterPack-Config-Settings)
- [GachaCube_Config.json]([Modding]-GachaCube-Config-Settings)