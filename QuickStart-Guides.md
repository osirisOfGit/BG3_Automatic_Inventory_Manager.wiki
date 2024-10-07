# Introduction

The following changes document guides to help use and configure Automatic Inventory Manager (AIM), in order of least complex to most complex.

Use the Pages sidebar on the right to easily navigate to different sections/guides. Guides are collapsed by default so you don't have to scroll for a million years to get back to the top. Click the obvious text to expand them.

Each guide includes a GIF version of the instructions for the visual learners - however, be aware that you will still have to read a lot to actually understand what's going on.

Have constructive feedback on this guide, or on the mod in general? Feature Requests? General comments? Post em to the [Nexus page](https://www.nexusmods.com/baldursgate3/mods/6163) - it may take me a few days to see/respond, but I do check it pretty regularly.

Want to contribute to this mod? I'm 100% open to it - just talk to me before you implement something major so we can discuss the best way to go about it, given the inherent complexity of this mod.

Prerequisites:

- Have launched the game at least once with AIM installed
  - This will initialize the configurations in  `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager` and load up the default `ALL_DEFAULTS` preset
- Know how to use your computer
  - This mod is fairly technical in nature - this will always be the case to some degree as the behavior is complicated and relies on users understanding and specifying internal game values. AIM seeks to simplify this process as much as possible by using the Human-readable variants of these values and exposing utilities such as the [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder), but be prepared for things like reading/modifying JSON files and navigating your file directories.
- Install a good editor - I recommend [Notepad++](https://notepad-plus-plus.org/) at a bare minimum ([support them if you like it!](https://notepad-plus-plus.org/donate/)) or [VSCode](https://code.visualstudio.com/)

## Understanding terms used by this guide

<details>
<summary> CLICK HERE TO EXPAND THIS SECTION </summary>

### Entities

An "Entity" in Baldurs Gate 3 is any character or item in the game that can be interacted with. Basically, if you can do something to it or put it into your inventory, it's an Entity.

### RootTemplate and Entity GUIDSTRINGS

All Entities are primarly identified by two values: The RootTemplate GUIDSTRING and the Entity GUIDSTRING

The RootTemplate is the common definition for a given type of entity - for example, if you have 5 small healing potions in your inventory, they all have the same exact RootTemplate - there's no differences between them. There's only one RootTemplate assigned to any given entity (a RootTemplate can have a RootTemplate, but this is irrelevant in the context of AIM).

A RootTemplate value looks like: `CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab`

This means that the game needs another way to tell the difference between different small healing potions that are loaded into the game, as each entity can have different tags, states, locations, etc - this is done via Entity GUIDSTRINGs.
An entity GUIDSTRING looks like `CONS_Potion_Healing_A_e24631b2-35b9-2e40-dc19-6582e9c398c4`

But wait, they look exactly the same? This is because the GUIDSTRING is made up of two parts: The String (`CONS_Potion_Healing_A_`), and the [GUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) (`e24631b2-35b9-2e40-dc19-6582e9c398c4`).

The RootTemplate for a given entity will always have the same GUIDSTRING - this will never change.

Each Entity for a given RootTemplate will have the same String, but will never have the same GUID as any other Entity with the same RootTemplate - for example, if you have two small healing potions in your inventory, they would look like:

| RootTemplate GUIDSTRING                          | Entity GUIDSTRING                                |
|--------------------------------------------------|--------------------------------------------------|
| `CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab` | `CONS_Potion_Healing_A_e24631b2-35b9-2e40-dc19-6582e9c398c4` |
| `CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab` | `CONS_Potion_Healing_A_f3b1c4d2-45a1-3e50-ec29-7593e9d398d5` |

Whenever you see the word `ROOT` or `ROOT TEMPLATE` in AIM, we're talking about the RootTemplate GUIDSTRING. If you see `ITEM`, we're talking about the Entity GUIDSTRING.

AIM processes Entities, as those are what get added to your inventory, but often evaluates how to sort them based on their RootTemplate.

Ordinarily, the Entity GUIDSTRING is generated when the object is loaded into the game, but some entities in Baldurs Gate can have a predictable Entity GUIDSTRINGs - this happens when the entity is unique (there can only ever be one of them in the game at any point in time), so their GUID is defined in the game files. These entities are few and far between, and rarely matter in the context of AIM, so don't worry about them.

### Entity Property Recorder

This a utility built into AIM that can be turned on via the config - see the [Wiki Entry](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder) for information on how to turn it on and use this. Most of the guides rely heavily on this (and will show how to reference it), as trying to find Entity information like the RootTemplate, Tags, EquipmentType, etc would be a massive slog and require a lot of interaction with the SE console otherwise.

</details>
<br/>

# Guide 1: I only want AIM to handle Camp Supplies, Books, and Gold

<details>
<summary> CLICK HERE TO VIEW THE GUIDE </summary>
This preset will do the following:

- Send all items tagged with `CAMPSUPPLIES` to the camp chest
- Send all items with the word `BOOK` in their Template identifier to the camp chest
- Consolidate all gold picked up by any party member to the party member with the most gold

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` in your text editor
3. Locate the `ACTIVE_PRESETS` section

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"ALL"
			]
		},
```

4. Replace `Automatic_Inventory_Manager-All-Defaults` with `Automatic_Inventory_Manager-Camp-Gold-Books`

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-Camp-Gold-Books" : 
			[
				"ALL"
			]
		},
```

5. Save file and (re)load a save
6. Done!

Relevant wiki sections:

- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#presets)

<details>
<summary> CLICK HERE TO SEE GIF VERSION OF INSTRUCTIONS </summary>

Right click -> Open in new tab for better resolution

![Gif showing how to swap to the CAMP_GOLD_BOOKS preset](./resources/Swapping%20to%20CAMP_GOLD_BOOKS%20preset.gif)

</details>

</details>

<br/>

# Guide 2: I want to use the default preset, but only for Weapons and Equipment

<details>
<summary> CLICK HERE TO VIEW THE GUIDE </summary>

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` in your text editor
3. Locate the `ACTIVE_PRESETS` and the `FILTER_PRESETS` section

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"ALL"
			]
		},
		"FILTERS_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"RootPartial",
				"Roots",
				"Weapons",
				"Tags",
				"Equipment"
			],
```

The `FILTERS_PRESETS` shows all the available presets that can be used (hindsight 20/20 on the naming), and which [ItemFilterMaps](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps) can be loaded from them. Using the value `ALL` tells AIM that you want every ItemFilterMap within that preset.

4. In the `ACTIVE_PRESETS` section, replace `ALL` with `"Weapons","Equipment"`

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"Weapons",
				"Equipment"
			]
		},
```

5. Save file and (re)load a save
6. Done!

Relevant wiki sections:

- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#customizing-preset-loading)
- [ItemFilterMaps](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps)

<details>
<summary> CLICK HERE TO SEE GIF VERSION OF INSTRUCTIONS </summary>

Right click -> Open in new tab for better resolution

![Gif showing how to swap to the CAMP_GOLD_BOOKS preset](./resources/Only%20enabling%20default%20WEAPONS%20and%20EQUIPMENT%20ItemFilterMaps.gif)

</details>
</details>

<br/>

# Guide 3: I want to understand why an item got sorted the way it was

This guide is incomplete due to severe stability issues with Hotfix #27 (and I'm hardlocked to it - workarounds haven't worked around it for me) - doing what I can until Larian gets on the "Hotfixes should be either be thoroughly tested or we should add Steam Betas to allow people to roll back" train (or Steam gets on GOG's level of game control - old-man-shakes-fist-at-cloud.jaypeg)

<details>
<summary> CLICK HERE TO VIEW THE GUIDE </summary>

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` in your text editor
3. Change `LOG_LEVEL` to `4`, save the file, and (re)load your game save.

```json
"LOG_LEVEL" : 4,
```

This increases the Logging threshold to DEBUG from INFO - you'll see more information in the log.txt now (NOT the ScriptExtender console - only ERROR, WARNING, and INFO logs get output there to avoid making it unreadable)

4. In-game, right-click the item in question and drop it, then pick it up using any character. This will clear AIM's PROCESSED tag, allowing it to be re-processed when you pick it up again. You can also pick it up using the same character as you originally did, for consistency, but AIM will still process the same way since it evaluates the whole party at once.
5. Open the `log.txt` in your text editor.

AUTHOR TODO: Execute a sample scenario in game, generate the log.txt, and walk through it. Also add a section for TRACE logging

</details>
<br/>

# Guide 4 (Future Guide): I want AIM's Defaults for Healing Potions, but I never want it to sort Greater Healing Potions for me

# Guide 5 (Future Guide): I want Javelins to go to my Wizard if nobody else has a Javelin equipped or in their inventory, reusing AIM's defaults

# Guide 6 (Future Guide): I want all Healing Potions to go to Karlach, only using AIM's defaults if she isn't in my party

# Guide 7 (Future Guide): I want all Healing Items to go to my melee classes, without using any of AIM's defaults
