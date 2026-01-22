What if I want to add my own collectible mod items to NomNom Collectibles UI? This is 100% possible and only requires 2 steps and some knowledge on how to make overrides.

I wont teach you how to create an override, there are plenty of videos on how to do this.

Step 1: You need to make sure you have a "Collectibles.c" file in your 4_world folder. How you do your file structure is up to you, however, below is an example of how I set up mine.

    NomNom_Override_Collections\Scripts\4_world\Entities\ItemBase\Collectibles.c

In this file you need to make sure all collectible items are extending off ```NomNom_ItemBase {};```. Example below using "OBARGS Collectible Mod"

    class SH_alien extends NomNom_ItemBase {};
    class SH_cyberdemon: NomNom_ItemBase {};
    class SH_Cybie: NomNom_ItemBase {};
    class SH_davoth: NomNom_ItemBase {};
    class SH_demon: NomNom_ItemBase {};
    class SH_doom_slayer: NomNom_ItemBase {};
    class SH_Gold_slayer: NomNom_ItemBase {};
    class SH_markiplier_slayer: NomNom_ItemBase {};
    class SH_mr_doomguy: NomNom_ItemBase {};
    class SH_predator_slayer: NomNom_ItemBase {};
    class SH_SpaceMan: NomNom_ItemBase {};
    class SH_robot: NomNom_ItemBase {};

Step 2: You need to make sure you add ```NomNom_Collectibles``` in the ```requiredAddons[]= {};``` section in your config.cpp root file. Below is an example

    class CfgPatches
    {
    	class NomNom_Override_CollectionsOBARG
    	{
    		units[]={};
    		weapons[]={};
    		requiredVersion=0.1;
    		requiredAddons[]= {NomNom_Collectibles};
    	};
    };

And thats it. Your now able to use OBARGS collectibles with NomNom Collectibles UI. Its important to know steps 1 and 2 only allow you to use the items with the collection system. You still need to create a proper override. And what I mean is file structure, how to pack a pbo, etc.