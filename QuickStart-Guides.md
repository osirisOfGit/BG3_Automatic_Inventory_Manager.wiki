# Introduction

This page can be reached via <https://tinyurl.com/aim-quickstart> - Nexus Mods homepage is [Automatic Inventory Manager (AIM)](https://www.nexusmods.com/baldursgate3/mods/6163)

These guides aim to help users understand how to use and configure Automatic Inventory Manager (AIM) - they present example scenarios designed to focus on different aspects of AIM, ordered from least complicated to most complicated.

Guides should ideally be read in order as they build off of each other -

1. Guides 1 and 2 show how to navigate to AIM's Script Extender folder and modify the configs
1. Guide 3 shows how to navigate and use the logs, plus gives an initial look at ItemFilters
1. Guide 4 shows how to use the Entity Property Recorder (EPR)
1. Guides 5-7 show how to understand and create ItemFilterMaps

Use the sidebar on the right to easily navigate to different guides.

Each guide includes a GIF version of the instructions for the visual learners (shoutout to [Screen2Gif](https://www.screentogif.com/)!) - however, be aware that you will still have to read a lot to actually understand what's going on.

Have constructive feedback on this guide, or on the mod in general? Feature Requests? General comments? Post em to the [Nexus page](https://www.nexusmods.com/baldursgate3/mods/6163) - it may take me a few days to see/respond, but I do check it pretty regularly.

Want to contribute to this mod? I'm 100% open to it - just talk to me before you implement something major so we can discuss the best way to go about it, given the inherent complexity of this mod.

Prerequisites:

- Have launched the game at least once with AIM installed
  - This will initialize the configurations in  `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager` and load up the default `ALL_DEFAULTS` preset
- Know how to use your computer
  - This mod is fairly technical in nature - this will always be the case to some degree as the behavior is complicated and relies on users understanding and specifying internal game values. AIM seeks to simplify this process as much as possible by using the Human-readable variants of these values and exposing utilities such as the [Entity Property Recorder (EPR)](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder), but be prepared for things like reading/modifying JSON files and navigating your file directories.
- Install a good editor - I recommend [Notepad++](https://notepad-plus-plus.org/) at a bare minimum ([support them if you like it!](https://notepad-plus-plus.org/donate/)) or [VSCode](https://code.visualstudio.com/)

## A note about Mod Configuration Menu (MCM)

AIM v2.4.0 introduces optional [MCM](https://www.nexusmods.com/baldursgate3/mods/9162) integration for all non-preset related config.json configurations - Preset support will need customization outside of what MCM natively supports, so that's on the roadmap, but I highly recommend it even in its current state as it makes changing logging levels, enabling EPR, and enabling other features much, much simpler, since you don't need to interact with the .json files or reload your saves/reset in the SE console.

The following guides will still show changing values via the config.json, as that's still actively supported and MCM does a really good job of being intuitive, but be aware that anything unrelated to Preset configuration can be done in either the config.json or the MCM UI.

<details>
<summary> CLICK HERE TO SEE MCM SCREENSHOTS </summary>

![Screenshot of the main MCM AIM Menu](./resources/MCM/MCM%20Main.png)

![Screenshot of the features MCM AIM menu](./resources/MCM/MCM%20Features.png)

</details>
