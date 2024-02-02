# General Philosophies
AIM is designed with four user-centric goals in mind:
1. Users should be able to modify native ItemFilterMaps with or without using a mod
1. Users should be able to add custom ItemFilterMaps with native ItemFilters with or without using a mod
1. Users should be able to add custom ItemFilters to native or custom ItemFilterMaps using a mod
1. Users should be able to disable the `Automatic` aspect of AIM and control when to execute the `IM` parts, using a mod (why? ¯\_(ツ)_/¯) 

Goal 1 and 2 are accomplished through the use of Presets and their associated .json files - any user can add, modify, or delete the entries and have those changes be picked up (see [Presets Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#presets))

Goals 2, 3, and 4 are accomplished by exposing the following APIs via the ModTable:
- ItemFilters, which contains the definitions for ItemMaps and all their subparts, and the functionality for choosing the appropriate ItemFilters for a given root/item/inventoryHolder
- PreFilterProcessors, which contain the, guess what, PreFilterProcessors that, guess what, process Per-Stack and Per-Item prefilters
- FilterProcessors, which contain the, guess what, FilterProcessors that, guess what, process filters.
- CoreProcessor, which sits on top of FilterProcessors
  - Exposed only for Goal 4


#### API Information
This project uses [LDoc](https://github.com/lunarmodules/ldoc) to generate its documentation, which can be found at [https://osirisofgit.github.io/BG3_Automatic_Inventory_Manager](https://osirisofgit.github.io/BG3_Automatic_Inventory_Manager/)

All documented modules, functions, and tables are accessible via Mods.Automatic_Inventory_Manager.{module} - an example of a mod that uses the API to register custom components (e.g. Presets, ItemFilterMaps, FilterProcessors) can be found at [Example/Mods/Mod_Using_AIM](https://github.com/osirisofgit/BG3_Automatic_Inventory_Manager/tree/master/Example/Mods/Mod_Using_AIM)