# Introduction

These guides aim to help users understand how to use and configure Automatic Inventory Manager (AIM) - they present example scenarios designed to focus on different aspects of AIM, ordered from least complicated to most complicated.

Guides should ideally be read in order as they build off of each other - for example, Guides 1 and 2 show how to navigate to AIM's Script Extender folder and modify the configs, and Guide 3 shows how to navigate and use the logs.

Use the Pages sidebar on the right to easily navigate to different sections/guides. Guides are collapsed by default so you don't have to scroll for a million years to get back to the top. Click the obvious text to expand them.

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

Whenever you see the word `ROOT` or `TEMPLATE` in AIM, we're talking about the RootTemplate GUIDSTRING. If you see `ITEM`, we're talking about the Entity GUIDSTRING.

AIM processes Entities, as those are what get added to your inventory, but often evaluates how to sort them based on their RootTemplate.

Ordinarily, the Entity GUIDSTRING is generated when the object is loaded into the game, but some entities in Baldurs Gate can have a predictable Entity GUIDSTRINGs - this happens when the entity is unique (there can only ever be one of them in the game at any point in time), so their GUID is defined in the game files. These entities are few and far between, and rarely matter in the context of AIM, so don't worry about them.

### Entity Property Recorder (EPR)

This a utility built into AIM that can be turned on via the config - see the [Wiki Entry](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder) for information on how to turn it on and use this. Most of the guides rely heavily on this (and will show how to reference it), as trying to find Entity information like the RootTemplate, Tags, EquipmentType, etc would be a massive slog and require a lot of interaction with the SE console otherwise.

</details>
<br/>

# 1: I only want AIM to handle Camp Supplies, Books, and Gold

<details>
<summary> CLICK HERE TO VIEW THE GUIDE </summary>
This preset will do the following:

- Send all items tagged with `CAMPSUPPLIES` to the camp chest
- Send all items with the word `BOOK` in their Template to the camp chest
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

<details>
<summary> CLICK HERE TO SEE GIF VERSION OF INSTRUCTIONS </summary>

Right click -> Open in new tab for better resolution

![Gif showing how to swap to the CAMP_GOLD_BOOKS preset](./resources/Swapping%20to%20CAMP_GOLD_BOOKS%20preset.gif)

</details>

</details>

<br/>
Relevant wiki sections:

- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#presets)

<br/>

# 2: I want to use the default preset, but only for Weapons and Equipment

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

<details>
<summary> CLICK HERE TO SEE GIF VERSION OF INSTRUCTIONS </summary>

Right click -> Open in new tab for better resolution

![Gif showing how to swap to the CAMP_GOLD_BOOKS preset](./resources/Only%20enabling%20default%20WEAPONS%20and%20EQUIPMENT%20ItemFilterMaps.gif)

</details>
</details>

<br/>
Relevant wiki sections:

- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#customizing-preset-loading)
- [ItemFilterMaps](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps)

<br/>

# 3: I want to understand why my healing potions got distributed the way they were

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

<details>
<summary> CLICK HERE TO SEE GIF OF TURNING ON LOGS - There won't be a gif of the stuff below, since it's just reading </summary>

Lower quality for size reasons - give it a min to load - right click -> open in new tab for better resolution

![Gif of enabling the logs and opening the log.txt](./resources/Enabling%20Debug%20Logs.gif)

</details>

<details>
<summary> PART 1: Introduction to the Logs </summary>

Right off the bat, we'll see a lot of information in this file.
Starting at the top:

```plaintext
77022321 Automatic_Inventory_Manager  [INFO] : AIM has begun initialization!
77022329 Automatic_Inventory_Manager  [INFO] : Mod Automatic_Inventory_Manager successfully registered 5 new itemFilterMaps under preset Automatic_Inventory_Manager-All-Defaults
77022337 Automatic_Inventory_Manager  [INFO] : Mod Automatic_Inventory_Manager successfully registered 3 new itemFilterMaps under preset Automatic_Inventory_Manager-Camp-Gold-Books
77022344 Automatic_Inventory_Manager  [INFO] : Loading filter preset Automatic_Inventory_Manager-All-Defaults
77022350 Automatic_Inventory_Manager  [INFO] : Merging Automatic_Inventory_Manager-All-Defaults/Roots.json into active itemFilterMaps
77022356 Automatic_Inventory_Manager  [INFO] : Merging Automatic_Inventory_Manager-All-Defaults/Tags.json into active itemFilterMaps
77022363 Automatic_Inventory_Manager  [INFO] : Merging Automatic_Inventory_Manager-All-Defaults/RootPartial.json into active itemFilterMaps
77022369 Automatic_Inventory_Manager  [INFO] : Merging Automatic_Inventory_Manager-All-Defaults/Equipment.json into active itemFilterMaps
77022376 Automatic_Inventory_Manager  [INFO] : Merging Automatic_Inventory_Manager-All-Defaults/Weapons.json into active itemFilterMaps
77022384 Automatic_Inventory_Manager  [DEBUG] : Finished loading in presets - finalized item maps are:
```

Logs are structured as follows:
`[TIMESTAMP] [MOD_NAME] [[LOG_LEVEL]] : [Log Message]` (Author TODO: make timestamps human readable)

You can see we've got a mix of info and debug logs right off the bat, but these aren't useful for our situation. If we ctrl-f and search for `Healing`, to find the logs for our Healing Potion, we'll come across:

```plaintext
77061586 Automatic_Inventory_Manager  [DEBUG] : 
----------------------------------------------------------
			STARTED
----------------------------------------------------------
77061598 Automatic_Inventory_Manager  [DEBUG] : 
	|item| = CONS_Potion_Healing_A_7e452640-a465-e14f-5732-aeb925874ff8
	|root| = CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab
	|inventoryHolder| = Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b
	|owner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|originalOwner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|directInventoryOwner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|itemStackSize| = 2
	|templateStackSize| = 2
	|computedItemFilter| = 
{
	"Filters" : 
	[
		{
			"CompareStrategy" : "LOWER",
			"TargetStat" : "HEALTH_PERCENTAGE"
		},
		{
			"CalculateStackUsing" : 
			{
				"TAGS" : 
				[
					"HEALING_POTION"
				]
			},
			"CompareStrategy" : "LOWER",
			"TargetStat" : "STACK_AMOUNT"
		},
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "STACK_AMOUNT"
		}
	],
	"PreFilters" : 
	{
		"STACK_LIMIT" : 2
	}
}
```

This marks the beginning of AIM processing any given item - from this point until the corresponding `FINISHED` block, only information about the item being processed will be present.

```plaintext
77062044 Automatic_Inventory_Manager  [DEBUG] : 
----------------------------------------------------------
			FINISHED in 453ms
----------------------------------------------------------
```

</details>

<details>
<summary> PART 2: What AIM is using to do the processing </summary>

Every `STARTED` block will be followed by a log similar to the following:

```plaintext
77061598 Automatic_Inventory_Manager  [DEBUG] : 
	|item| = CONS_Potion_Healing_A_7e452640-a465-e14f-5732-aeb925874ff8
	|root| = CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab
	|inventoryHolder| = Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b
	|owner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|originalOwner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|directInventoryOwner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|itemStackSize| = 2
	|templateStackSize| = 2
	|computedItemFilter| = 
{
	"Filters" : 
	[
		{
			"CompareStrategy" : "LOWER",
			"TargetStat" : "HEALTH_PERCENTAGE"
		},
		{
			"CalculateStackUsing" : 
			{
				"TAGS" : 
				[
					"HEALING_POTION"
				]
			},
			"CompareStrategy" : "LOWER",
			"TargetStat" : "STACK_AMOUNT"
		},
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "STACK_AMOUNT"
		}
	],
	"PreFilters" : 
	{
		"STACK_LIMIT" : 2
	}
}
```

This represents two main categories of information:

1. Information about the item being processed, as given to AIM by the game

```plaintext
	|item| = CONS_Potion_Healing_A_7e452640-a465-e14f-5732-aeb925874ff8
	|root| = CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab
	|inventoryHolder| = Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b
	|owner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|originalOwner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|directInventoryOwner| = 6922eea6-c4e2-0600-d4bc-859f69b2273b
	|itemStackSize| = 2
	|templateStackSize| = 2
```

All of this information is provided by BG3 to AIM - this is mainly used to identify the correct item log that you're trying to investigate, and also sanity check that your item has the correct properties. Most of this isn't useful 95% of the time, but be aware that `itemStackSize` represents the amount of items in the stack that you're picking up - this may differ from what the in-game tooltip says it is, especially if you're using mods. There's no fix for this that i'm aware of - it's just a glitch in the game.

2. Information about the filters being used to process the item, as determined by AIM

```plaintext
	|computedItemFilter| = 
{
	"Filters" : 
	[
		{
			"CompareStrategy" : "LOWER",
			"TargetStat" : "HEALTH_PERCENTAGE"
		},
		{
			"CalculateStackUsing" : 
			{
				"TAGS" : 
				[
					"HEALING_POTION"
				]
			},
			"CompareStrategy" : "LOWER",
			"TargetStat" : "STACK_AMOUNT"
		},
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "STACK_AMOUNT"
		}
	],
	"PreFilters" : 
	{
		"STACK_LIMIT" : 2
	}
}
```

You can match these filters back to the ones that are at the top of the log.txt, but that's beyond the scope of this guide - we'll talk more about ItemFilterMaps in later guides.

For now, we need to know the following points:

- Each item in the stack is executed independently, one at a time
- Filters are processed in the order shown, so:

```json
	[
		{ -- FIRST
			"CompareStrategy" : "LOWER",
			"TargetStat" : "HEALTH_PERCENTAGE"
		},
		{ -- SECOND
			"CalculateStackUsing" : 
			{
				"TAGS" : 
				[
					"HEALING_POTION"
				]
			},
			"CompareStrategy" : "LOWER",
			"TargetStat" : "STACK_AMOUNT"
		},
		{ -- THIRD
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "STACK_AMOUNT"
		}
	],
```

- Prefilters are run before Filters, and come in two varieties - Per-Stack and Per-Item. The [PreFilters Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#prefilters) lists `STACK_LIMIT` as a per-item PreFilter, so this will be executed twice, since there are 2 items in the stack (`|itemStackSize| = 2`)
- All items are automatically run with the `ENCUMBRANCE` per-item PreFilter, as specified by [PreFilters Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#prefilters) (Author TODO: Add this earlier, so it shows up in the log)

</details>

<details>
<summary> PART 3: But what does it _mean_? </summary>
AIM aims to have logs be as self-explanatory as possible, so you should be able to understand what's going on just by reading them - this section will just highlight important things to know.

- Each PreFilter has a start and ending log. For `STACK_LIMIT`, this looks like:

```plaintext
77061853 Automatic_Inventory_Manager  [DEBUG] : Processing Per-Item PreFilter STACK_LIMIT
... Processing logs ...
77062004 Automatic_Inventory_Manager  [DEBUG] : After processing per-item PreFilter STACK_LIMIT, eligible party members are [
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b"
]
```

For this scenario, this is the reason both healing potions got to sent to our Tav. We can see two identical logs for `STACK_LIMIT` in this item log:

```plaintext
77061801 Automatic_Inventory_Manager  [DEBUG] : After processing per-item PreFilter STACK_LIMIT, eligible party members are [
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b"
]
77061815 Automatic_Inventory_Manager  [DEBUG] : Chose winner Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b, new winners table is:
{
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 1,
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 0,
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
}

... More Logs ...

77062004 Automatic_Inventory_Manager  [DEBUG] : After processing per-item PreFilter STACK_LIMIT, eligible party members are [
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b"
]
77062017 Automatic_Inventory_Manager  [DEBUG] : Chose winner Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b, new winners table is:
{
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 2,
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 0,
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
}
```

This results in:

```plaintext
77062027 Automatic_Inventory_Manager  [DEBUG] : Final results are: {
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 2,
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 0,
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
}
77062035 Automatic_Inventory_Manager  [INFO] : Target Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b was determined to be inventoryHolder for 2 of CONS_Potion_Healing_A_7e452640-a465-e14f-5732-aeb925874ff8
```

So our Tav, who picked up the two potions, was determined to be the best candidate for both potions as they're the only one with less than 2 of that exact potion type.

</details>

<details>
<summary> PART 4: Okay, but what if nobody had any healing potions? (Trace logging, this one is a doozy. I'll improve debug logs next release so this won't be as necessary for the average user) </summary>
Lets look! If we remove all the healing potions from everyone's inventories and drop them on the ground, then just pick two up, we can see the log has changed somewhat:

```plaintext
81886202 Automatic_Inventory_Manager  [DEBUG] : Processing Per-Item PreFilter STACK_LIMIT
81886217 Automatic_Inventory_Manager  [DEBUG] : Calculating total count in inventory of Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b
81886229 Automatic_Inventory_Manager  [DEBUG] : Found 2 already in Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b's inventory
81886241 Automatic_Inventory_Manager  [DEBUG] : Brought down Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b's, the inventoryHolder of the item, total item count of 2 by 2
81886255 Automatic_Inventory_Manager  [DEBUG] : Total item count for Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b is 0
81886265 Automatic_Inventory_Manager  [DEBUG] : Calculating total count in inventory of S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679
81886281 Automatic_Inventory_Manager  [DEBUG] : Total item count for S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679 is 0
81886295 Automatic_Inventory_Manager  [DEBUG] : Calculating total count in inventory of S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604
81886305 Automatic_Inventory_Manager  [DEBUG] : Total item count for S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604 is 0
81886319 Automatic_Inventory_Manager  [DEBUG] : Calculating total count in inventory of S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12
81886335 Automatic_Inventory_Manager  [DEBUG] : Total item count for S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12 is 0
81886348 Automatic_Inventory_Manager  [DEBUG] : After processing per-item PreFilter STACK_LIMIT, eligible party members are [
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b",
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679",
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604",
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12"
]
```

Okay, so now everyone in the party is eligible, because nobody has any potions in their inventory (Tav picked up 2, but had 0 in their inventory already, so they got math'd and reduced to 0).

If we investigate some more, we see.. well, less useful information.

```plaintext
81886360 Automatic_Inventory_Manager  [DEBUG] : Processing Per-Item PreFilter ENCUMBRANCE
81886375 Automatic_Inventory_Manager  [DEBUG] : After processing per-item PreFilter ENCUMBRANCE, eligible party members are [
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b",
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679",
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604",
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12"
]
81886391 Automatic_Inventory_Manager  [DEBUG] : Chose winner S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604, new winners table is:
{
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 0,
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 1,
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
}
```

No information as to why Gale was chosen as the winner this round. We can get this information by increasing `"LOG_LEVEL"` to `"LOG_LEVEL" : 5,`, which represents `TRACE` logs. These logs are extremely detailed, so they should only be enabled when you're deep-diving a scenario like this.

After turning on TRACE logs, we can now see some useful information:

```plaintext
82351109 Automatic_Inventory_Manager  [TRACE] : FilterProcessor finished iteration in 0ms - param map is 
{
	"customItemFilterFields" : [],
	"filter" : 
	{
		"CompareStrategy" : "LOWER",
		"TargetStat" : "HEALTH_PERCENTAGE"
	},
	"inventoryHolder" : "Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b",
	"item" : "CONS_Potion_Healing_A_181740f5-2f24-b3a1-1558-ac50714f6430",
	"prefilters" : 
	{
		"ENCUMBRANCE" : "",
		"STACK_LIMIT" : 2
	},
	"root" : "CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab",
	"targetsWithAmountWon" : 
	{
		"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 0,
		"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 0,
		"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
		"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
	},
	"winners" : 
	[
		"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604"
	],
	"winningVal" : 64.285713195800781
}
82351120 Automatic_Inventory_Manager  [DEBUG] : Chose winner S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604, new winners table is:
{
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 0,
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 1,
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
}
82351133 Automatic_Inventory_Manager  [TRACE] : Winning command: {
	"CompareStrategy" : "LOWER",
	"TargetStat" : "HEALTH_PERCENTAGE"
}
```

This log tells us the following:

1. The `HEALTH_PERCENTAGE` filter had just been run

```plaintext
82351109 Automatic_Inventory_Manager  [TRACE] : FilterProcessor finished iteration in 0ms - param map is 
{
	...
	"filter" : 
	{
		"CompareStrategy" : "LOWER",
		"TargetStat" : "HEALTH_PERCENTAGE"
	},
	...
```

2. Gale was the only winner once that filter was finished, because they had a health percentage of `64.29%`

```plaintext
	"winners" : 
	[
		"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604"
	],
	"winningVal" : 64.285713195800781
```

3. Because of this, they were chosen as the winner of the item

```plaintext
82351120 Automatic_Inventory_Manager  [DEBUG] : Chose winner S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604, new winners table is:
{
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 0,
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 1,
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
}
82351133 Automatic_Inventory_Manager  [TRACE] : Winning command: {
	"CompareStrategy" : "LOWER",
	"TargetStat" : "HEALTH_PERCENTAGE"
}
```

If everyone in the party had the same Health %, then we'd notice a couple of things:

- This log took a _lot_ longer to generate, and the UI wasn't responding to us, because a lot more processing (and therefore TRACE logging) had to happen, which is expensive. This operation would be much, much faster if the log level was set to `3` (`INFO`)

```plaintext
----------------------------------------------------------
			FINISHED in 1773ms
----------------------------------------------------------
```

- There are multiple winners for the `HEALTH_PERCENTAGE` filter now, since everyone is full health

```plaintext
82965312 Automatic_Inventory_Manager  [TRACE] : FilterProcessor finished iteration in 0ms - param map is 
{
...
	"filter" : 
	{
		"CompareStrategy" : "LOWER",
		"TargetStat" : "HEALTH_PERCENTAGE"
	},
...
	"winners" : 
	[
		"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b",
		"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679",
		"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604",
		"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12"
	],
	"winningVal" : 100.0
}
```

but also for both `STACK_AMOUNT` filters, since nobody has any small healing potions. This means that AIM chooses a winner randomly, since we couldn't isolate a single winner after processing all the filters:

```plaintext
82965980 Automatic_Inventory_Manager  [TRACE] : FilterProcessor finished iteration in 95ms - param map is 
{
...
	"filter" : 
	{
		"CompareStrategy" : "HIGHER",
		"TargetStat" : "STACK_AMOUNT"
	},
...
	"winners" : 
	[
		"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b",
		"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679",
		"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604",
		"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12"
	],
	"winningVal" : 0
}
82965987 Automatic_Inventory_Manager  [DEBUG] : Chose winner Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b, new winners table is:
{
	"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 1,
	"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 0,
	"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
	"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
}
82966015 Automatic_Inventory_Manager  [TRACE] : Winning command: {
	"CompareStrategy" : "HIGHER",
	"TargetStat" : "STACK_AMOUNT"
}
```

(Author TODO: Make it more clear that the winner was random)

However, now that we've given a potion to Tav, they'll be excluded from being able to win the next potion thanks to the second `STACK_AMOUNT` filter:

```plaintext
82966775 Automatic_Inventory_Manager  [TRACE] : FilterProcessor finished iteration in 530ms - param map is 
{
...
	"filter" : 
	{
		"CalculateStackUsing" : 
		{
			"TAGS" : 
			[
				"HEALING_POTION"
			]
		},
		"CompareStrategy" : "LOWER",
		"TargetStat" : "STACK_AMOUNT"
	},
...
	"targetsWithAmountWon" : 
	{
		"Elves_Female_High_Player_6922eea6-c4e2-0600-d4bc-859f69b2273b" : 1,
		"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 0,
		"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12" : 0,
		"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679" : 0
	},
	"winners" : 
	[
		"S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679",
		"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604",
		"S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12"
	],
	"winningVal" : 0
}
```

</details>

</details>

<br/>
Relevant Wiki Sections:

- [Configurations](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#available-configurations)
- [Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#filters)
- [PreFilters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#prefilters)

<br/>

# 4: I want AIM's Defaults for Healing Potions, but I never want it to sort Greater Healing Potions for me

<details>
<summary> CLICK HERE TO VIEW THE GUIDE </summary>

In order to accomplish this, we'll be adding the Greater Healing Potion RootTemplate to AIM's [ItemBlackList](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#blacklisting-items)
, so before we get started, we need to identify what the RootTemplate of this item is.

The preferred way is to use the [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder), as that will tell us exactly what the template is
just by using the game.

<details>
<summary> CLICK HERE FOR USING THE ENTITY PROPERTY RECORDER </summary>

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` and change `"RECORD_APPLICABLE_ENTITY_PROPS" : 0,` to `"RECORD_APPLICABLE_ENTITY_PROPS" : 1,`, save the file and (re)load your save
    1. An alternative to reloading your save is to execute the `reset` command in the [ScriptExtender console](https://github.com/Norbyte/bg3se), if you have it enabled (the gif below shows this method)
3. Drop the Greater Healing Potion from your inventory, then pick it up again. The `RecordedEntityProperties.json` file will now be created in the same directory as the config.json and log.txt
4. Open the `RecordedEntityProperties.json` file - you'll see the following entry now:

```json
{
	"CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20" : 
	{
		"Automatic_Inventory_Manager" : 
		{
			"Tags" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Tags"
					]
				},
				"Value" : 
				[
					"OBJ_TINY_SPIN",
					"SHOPTRIGGER_FOR_SALE",
					"DRINK",
					"CONSUMABLE",
					"POTION",
					"ALCH_SOLUTION_POTION",
					"ALCH_SOLUTION",
					"HEALING_POTION",
					"AI_THROWITEM",
					"WEIGHT_TINY"
				]
			},
			"uuid" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Roots",
						"RootPartial"
					]
				},
				"Value" : "CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20"
			}
		}
	}
}
```

The [Entity Property Recorder Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder) explains how to read this file -
for the purposes of this guide, we can either take the `"Value"` of the `"uuid"` section, or just the key of the whole entry, `"CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20"` - they're the same value, the RootTemplate GUIDSTRING.

<details>
<summary> CLICK HERE TO SEE THE GIF OF ENABLING THE ENTITY PROPERTY RECORDER </summary>

Right click -> Open in new tab for better resolution

![Gif of enabling the Entity Property Recorder](./resources/Guide%204/Using%20the%20Entity%20Property%20Recorder.gif)

</details>

</details>

<br/>

But what if we don't have a Greater Healing Potion in our inventory? We could just google the RootTemplate, that information is probably out there - alternatively, we could try looking it up using the most excellent [Modders MultiTool Game Explorer](https://github.com/ShinyHobo/BG3-Modders-Multitool/wiki/GameObject-Explorer)
Personally, this is a last resort since the game files aren't really meant for this kind of lookup, so it can be hard to know what to search for, but it can work for the more basic items.

<details>
<summary> CLICK HERE TO SEE HOW TO USE THE MULTITOOL GAME EXPLORER </summary>

1. Follow <https://github.com/ShinyHobo/BG3-Modders-Multitool/wiki/GameObject-Explorer> to open the Game Object Explorer
1. Select the `item` dropdown and search for `Greater Healing`
1. Click on the `(+)` icon next to the `CONS_Potion_Healing_A_Greater` entry

Comparing this to the Entity Property Recorder, we can see that the `Name` field represents the `String` portion of the GUIDSTRING, and the `MapKey` represents the `GUID` portion.

![Screenshot comparing GameObjectExplorer to EntityPropertyRecorder](./resources/Guide%204/GameObjectExplorer.png)

We can combine the two together, making `CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20` (don't forget the `_` between the String and the GUID)

<details>
<summary> CLICK HERE TO SEE THE GIF OF USING THE GAME OBJECT EXPLORER </summary>

Right click -> Open in new tab for better resolution

![Gif of using the game object explorer](./resources/Guide%204/Using%20the%20Game%20Object%20Explorer.gif)

</details>

</details>

<br/>

Now that we have our Root, `CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20`, we'll do the following:

1. Open the `ItemBlackList.json`
2. Change the `RootTemplates` section to:

```json
	"RootTemplates" : 
	[
		"FOCUSLODESTONES",
		"TMOG",
		"FallenStar_Wifi_",
		"CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20"
	],
```

We can either use the whole Root GUIDSTRING here, or just part of it - AIM supports partial lookups (and is always case-insensitive), but full string matches are marginally faster and much more explicit (in case someone decides to mod in a RootTemplate that shares the same String, but has a different GUID for some reason), so we'll just go with that.

Why not the Items section? That's for Entity GUIDSTRINGs - that's more for Unique items that don't have dynamic GUIDSTRINGs, and you don't want to blacklist every item with the same Root for whatever reason. 99.99% of the time, you don't have a reason to use this.

3. (Re)load your save, or reset via the SE console
4. Drop the item, pick it up again - you'll see an info log for this now!
5. If you enabled the EntityPropertyRecorder, you'll probably want to disable it - it can have a meaningful performance impact when dealing with a lot of items in a short amount of time, so if you're not using it, it's better to just disable it.

`5729127 Automatic_Inventory_Manager  [INFO] : RootTemplate CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20 was found in the blacklist!`

<details>
<summary> CLICK HERE TO SEE THE GIF OF MODIFYING THE ITEMBLACKLIST </summary>

Right click -> Open in new tab for better resolution

![Gif of modifying the ItemBlackList](./resources/Guide%204/Modifying%20the%20ItemBlackList.gif)

</details>

</details>

<br/>
Relevant wiki sections:

- [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder)
- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [ItemBlackList](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#blacklisting-items)

<br/>

# 5: I want Javelins to go to my Wizard if nobody else has a Javelin equipped, in their inventory, or is Proficient with it, reusing AIM's defaults

<details>
<summary> CLICK HERE TO VIEW THE GUIDE </summary>

Here's where we create our first filter!

<details>
<summary> Part 1: Getting the Item information we need to make our Filter </summary>
For this guide, we only want our custom filter to process Javelins, so like in Guide 4, we need to know the RootTemplate right?

Here's the problem: if we look in [ShinyHobo's GameObject Explorer](https://github.com/ShinyHobo/BG3-Modders-Multitool/wiki/GameObject-Explorer) again, we can see there are quite a few RootTemplates for Javelins:

![Screenshot showing different types of javelins](./resources/Guide%205/Types%20of%20Javelins.png)

As we mentioned in the [Terms Section](#understanding-terms-used-by-this-guide), AIM only looks at the immediate RootTemplate of the item being processed, but RootTemplates can have RootTemplates - AIM could implement recursive template checking, but that's a pain and not particularly reliable, especially when you add mods into the mix (which aren't required to adhere Larian's naming scheme for items, AFAIK (as far as I know) - they have to be valid GUIDSTRINGs, but I could make a javelin with the Root `AIM_Goblins_ShortSpear_{GUID}` and not inherit from the other Javelin Roots). Is there a better way? Let's check the Entity Property Recorder (EPR):

<details>
<summary>CLICK HERE TO SEE EPR ENTRY FOR A BASIC JAVELIN </summary>

```json
	"WPN_HUM_Javelin_A_0_0a7adc8d-b561-4f81-a8f2-ec07b5d54955" : 
	{
		"Automatic_Inventory_Manager" : 
		{
			"Equipable.Slot" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Equipment"
					]
				},
				"Value" : "Melee Main Weapon"
			},
			"EquipmentType" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Equipment",
						"Weapons"
					]
				},
				"Value" : "Javelin"
			},
			"Tags" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Tags"
					]
				},
				"Value" : 
				[
					"SHOPTRIGGER_FOR_SALE",
					"WEAPONTAG",
					"WPN_VFX_SPEAR",
					"AI_THROWITEM",
					"WPN_JAVELIN",
					"METAL",
					"WEIGHT_TINY"
				]
			},
			"uuid" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Roots",
						"RootPartial",
						"Equipment",
						"Weapons"
					]
				},
				"Value" : "WPN_HUM_Javelin_A_0_0a7adc8d-b561-4f81-a8f2-ec07b5d54955"
			}
		}
	},
```

</details>

<br/>

We can see a few potential options:

- `TAGS` shows there's a `"WPN_JAVELIN"` tag that we can use, but that seems kind of odd - plus, any mods that add Javelins would need to know about and implement this tag, and we're not really sure that's a guarantee
- There's `"Equipable.Slot"` of `"Melee Main Weapon"`, but that doesn't limit it down to javelins, so that's no good
- There's `EquipmentType` of `Javelin` - this seems most reliable, as it's a fundamental property of the item, not an arbitrary tag, and it's very specific.

How do we know this is reliable? Well, I happen to have a different kind of Javelin in my inventory - BOOAL's Arms.

<details>
<summary>CLICK HERE TO SEE BOOAL'S ARMS EPR ENTRY</summary>

Side note, this is also the reason using the Modder's MultiTool GameObject Explorer is a last resort for me - i never would have guessed that the RootTemplate for `BOOAL'S Arms` would be `WPN_Kuotoa_Javelin_A_1`

```json
	"WPN_Kuotoa_Javelin_A_1_8fdd7b33-6740-4d15-935c-9e54f54e16d4" : 
	{
		"Automatic_Inventory_Manager" : 
		{
			"Equipable.Slot" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Equipment"
					]
				},
				"Value" : "Melee Main Weapon"
			},
			"EquipmentType" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Equipment",
						"Weapons"
					]
				},
				"Value" : "Javelin"
			},
			"Tags" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Tags"
					]
				},
				"Value" : 
				[
					"SHOPTRIGGER_FOR_SALE",
					"WEAPONTAG",
					"WPN_VFX_SPEAR",
					"AI_THROWITEM",
					"WPN_JAVELIN",
					"WEIGHT_TINY"
				]
			},
			"uuid" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Roots",
						"RootPartial",
						"Equipment",
						"Weapons"
					]
				},
				"Value" : "WPN_Kuotoa_Javelin_A_1_8fdd7b33-6740-4d15-935c-9e54f54e16d4"
			}
		}
	},
```

</details>

<br/>

We can see this has the same `EquipmentType` of `Javelin`, and also the `WPN_JAVELIN` tag, so either would work for at least those items. Is this a guarantee for all Javelins? Nope, but there's no way to guarantee that, especially when you add mods to the mix. We just have to make our best guess, and identify edge cases when/if they come up.

I prefer my reasoning for using `EquipmentType`, so let's use that - EPR tells us that it:

```json
	"Can Be Applied To" : 
	{
		"FilterFields" : 
		[
			"Key",
			"CalculateStackUsing"
		],
		"ItemFilterFields" : 
		[
			"Filters"
		],
		"ItemFilterMaps" : 
		[
			"Equipment",
			"Weapons"
		]
	},
```

So we know we can use `JAVELIN` as the key in the `Equipment` or the `Weapons` ItemFilterMaps.

</details>

<details>
<summary> Part 2: Understanding AIM's Default Filters and how our filter should be defined </summary>

Now that we know we're going to be in the `Equipment.json` or `Weapons.json`, let's go look at what entries AIM has for those.

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` and identify which Preset we have enabled and where the `PRESETS_DIR` is set to - by default, this will be:

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : -- The Preset we'll be looking at
			[
				"ALL"
			]
		},
		"FILTERS_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : -- The entry tied to the Active Preset which documents the available ItemFilterMaps
			[
				"RootPartial",
				"Tags",
				"Equipment",
				"Roots",
				"Weapons"
			],
			"Automatic_Inventory_Manager-Camp-Gold-Books" : 
			[
				"RootPartial",
				"Roots",
				"Tags"
			]
		},
		"PRESETS_DIR" : "presets" -- The File Directory that all presets live in
	},
```

The following steps will assume you're just using the defaults, but they apply for any configuration - just follow the values.

3. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager\presets\Automatic_Inventory_Manager-All-Defaults`

Here, we'll see .json files corresponding to each item in the `FILTERS_PRESETS` list:

![Screenshot of Presets Directory matching up with FILTERS_PRESETS](./resources/Guide%205/Presets%20Directory.png)

Each of these files represents an [ItemFilterMap](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps), which is a collection of [ItemFilters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfilters) that are mapped to Keys - the Keys that can be used are detailed by EPR, but know that all ItemFilterMaps accept Roots as keys. In this case, as revealed by EPR in Part 1, `Javelin` can be used as a key in the `Equipment` and `Weapons` ItemFilterMaps.

Let's go ahead and open both of those files up, to see what AIM is currently doing (as of AIM v2.3.0):

![Screenshot of the Weapons and Equipment ItemFilterMaps](./resources/Guide%205/Weapons%20and%20Equipment%20ItemFilterMaps.png)

Pretty straightforward right? As detailed in the [ItemFilterMaps Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps), Equipment and Weapons ItemFilterMaps are able to use `ALL` as a key, because we can just call the internal game function `Osi.IsEquipable` and `Osi.IsWeapon` to determine if we should be loading these filters for a given item - this way, we can define a set of filters that work for an extremely broad spectrum of items, since AIM will inspect an item's relevant properties as it's run through each filter.

So, how do we understand what these filters are doing, especially in the context of Javelins? We can read about each specific filter in the [Compare Filters Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#compare-filters), but if we're wanting to confirm the order of these filters, and that they're even used for Javelins, we can go ahead and enable Debug logs (as shown in guide 3) and compare the log against the ItemFilterMaps:

![Screenshot comparing the Javelin Debug Log to the ItemFilterMaps](./resources/Guide%205/Comparing%20debug%20log%20to%20ItemFilterMaps.png)

As covered in Guide 3, Filters are executed sequentially, and Filters can have arbitrary prioriites (1 being the highest priority), as covered in the [Filters Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#filters), so if we're wanting to send our Javelins to our Wizard only if nobody else has one on them or is proficient with them, we now know our Filter can be defined with any priority between 53 and 90.

Referencing the [Compare Filters Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#targetstat) again, we can also determine that the `IS_ONE_OF_CLASS_OR_SUBCLASS` CompareFilter will allow us to choose our Wizard as the winner when that particular filter is run. How do we know what value to use for this? Entity Property Recorder! It records every party member on level load or when they join the party, so let's look at Gale, since he's a wizard:

<details>
<summary> CLICK HERE FOR GALE'S EPR RECORD </summary>

```json
"S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604" : 
	{
		"Automatic_Inventory_Manager" : 
		{
			"Class" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"IS_ONE_OF_CLASS_OR_SUBCLASS"
					],
					"ItemFilterFields" : 
					[
						"Filters",
						"PreFilters"
					],
					"ItemFilterMaps" : 
					[
						"ALL"
					],
					"PreFilterFields" : 
					[
						"EXCLUDE_CLASSES_AND_SUBCLASSES"
					]
				},
				"Value" : 
				[
					"Wizard"
				]
			},
			"SubClass" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"IS_ONE_OF_CLASS_OR_SUBCLASS"
					],
					"ItemFilterFields" : 
					[
						"Filters",
						"PreFilters"
					],
					"ItemFilterMaps" : 
					[
						"ALL"
					],
					"PreFilterFields" : 
					[
						"EXCLUDE_CLASSES_AND_SUBCLASSES"
					]
				},
				"Value" : 
				[
					"EvocationSchool"
				]
			},
			"uuid" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Target"
					],
					"ItemFilterFields" : 
					[
						"Filters",
						"PreFilters"
					],
					"ItemFilterMaps" : 
					[
						"All"
					],
					"PreFilterFields" : 
					[
						"EXCLUDE_PARTY_MEMBERS"
					]
				},
				"Value" : "S_Player_Gale_ad9af97d-75da-406a-ae13-7071c563f604"
			}
		}
	},
```

</details>

Their `Class` record shows:

```json
			"Class" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"IS_ONE_OF_CLASS_OR_SUBCLASS"
					],
					"ItemFilterFields" : 
					[
						"Filters",
						"PreFilters"
					],
					"ItemFilterMaps" : 
					[
						"ALL"
					],
					"PreFilterFields" : 
					[
						"EXCLUDE_CLASSES_AND_SUBCLASSES"
					]
				},
				"Value" : 
				[
					"Wizard"
				]
			},
```

so our `"IS_ONE_OF_CLASS_OR_SUBCLASS"` CompareFilter will have the TargetSubStat of `"Wizard"`

</details>

<details>
<summary> Part 3: Constructing our Preset and Filter </summary>

In order to implement our Filter, we need to create our own Preset first, as explained by the [Presets Wiki](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#presets) and [Adding Custom Presets Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#adding-custom-presets). This is a fairly simple process:

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager` and open the config.json
2. In the `FILTERS_PRESETS` section, we'll make our own entry, so AIM knows where to find our Preset and what ItemFilterMaps are valid for it when we make it active:

```json
		"FILTERS_PRESETS" : 
		{
			"My_Custom_Preset" : 
			[
				"Weapons"
			],
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"Roots",
				"Equipment",
				"Weapons",
				"Tags",
				"RootPartial"
			],
			"Automatic_Inventory_Manager-Camp-Gold-Books" : 
			[
				"Roots",
				"RootPartial",
				"Tags"
			]
		},
```

As previously mentioned, we could use the `Equipment` or the `Weapons` ItemFilterMaps, but since Javelins are weapons, we're going to go with Weapons for organizational purposes.

It's heavily recommended you don't leave any spaces in your Preset names, as that can cause some complications during AIM's File System lookups.

3. We also want to make sure this preset is used, so we're going to define it inside the `ACTIVE_PRESETS` array - since we know we're not creating a filter that competes with any of AIM's, we don't have to care about the order that we define the `ACTIVE_PRESETS` in (Guide 6 will cover this), so lets define it after AIM:

```json
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"ALL"
			],
			"My_Custom_Preset" : 
			[
				"Weapons"
			]
		},
```

We could use `ALL` here as well if we want to - in this case, it doesn't matter.

4. Now that we've defined our Preset for AIM, lets actually create it by making a folder with the exact same name under the `presets` directory, and the Weapons.json

![Screenshot showing the custom preset folder and weapons.json file](./resources/Guide%205/Custom%20Preset%20Folder%20and%20File.png)

5. Lets go ahead and actually construct our Filter now, per the specification of:

```json
{
	KEY:
	{
		"Filters":
		{
			PRIORITY:
			{
				FILTER_FIELDS
			}
		}
	}
}
```

so:

```json
{
	"Javelin" : 
	{
		"Filters" : 
		{
			"54" : 
			{
				"TargetStat" : "IS_ONE_OF_CLASS_OR_SUBCLASS",
				"TargetSubStat": "Wizard"
			}
		}
	}
}
```

we could also do `"TargetSubStat": [ "Wizard" ]`, but since we're only specifying one value, it doesn't matter. If we were doing `Wizard` and, say, `Barbarian`, we would _have_ to do `"TargetSubStat": [ "Wizard", "Barbarian" ]`

6. Save our files, (re)load or reset the game, and give it a try!

<details>
<summary> CLICK HERE TO SEE DEBUG LOGS SHOWING THIS WORKING </summary>

(I had to respec Karlach into a wizard as humans automatically have Javelin Proficiency)

```plaintext
16855386 Automatic_Inventory_Manager  [DEBUG] : 
	|item| = WPN_HUM_Javelin_A_0_a8e2a60c-71c9-a584-d3b0-f105602a7025
	|root| = WPN_HUM_Javelin_A_0_0a7adc8d-b561-4f81-a8f2-ec07b5d54955
	|inventoryHolder| = Elves_Female_High_Player_4761061e-fc47-00a2-e51d-e15a5a66571d
	|owner| = 4761061e-fc47-00a2-e51d-e15a5a66571d
	|originalOwner| = 4761061e-fc47-00a2-e51d-e15a5a66571d
	|directInventoryOwner| = 4761061e-fc47-00a2-e51d-e15a5a66571d
	|itemStackSize| = 2
	|templateStackSize| = 2
	|computedItemFilter| = 
{
	"Filters" : 
	[
		{
			"TargetStat" : "HAS_TYPE_EQUIPPED"
		},
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "STACK_AMOUNT"
		},
		{
			"CalculateStackUsing" : 
			{
				"ARMOR_TYPES" : 
				[
					"SELF"
				],
				"EQUIPMENT_TYPES" : 
				[
					"SELF"
				]
			},
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "STACK_AMOUNT"
		},
		{
			"TargetStat" : "PROFICIENCY"
		},
		{
			"TargetStat" : "IS_ONE_OF_CLASS_OR_SUBCLASS",
			"TargetSubStat" : "Wizard"
		},
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "WEAPON_ABILITY"
		},
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "WEAPON_SCORE"
		}
	],
	"PreFilters" : []
}

...

17404397 Automatic_Inventory_Manager  [TRACE] : FilterProcessor finished iteration in 0ms - param map is 
{
	"customItemFilterFields" : [],
	"filter" : 
	{
		"TargetStat" : "IS_ONE_OF_CLASS_OR_SUBCLASS",
		"TargetSubStat" : "Wizard"
	},
	"inventoryHolder" : "Elves_Female_High_Player_4761061e-fc47-00a2-e51d-e15a5a66571d",
	"item" : "WPN_HUM_Javelin_A_0_a8e2a60c-71c9-a584-d3b0-f105602a7025",
	"prefilters" : 
	{
		"ENCUMBRANCE" : ""
	},
	"root" : "WPN_HUM_Javelin_A_0_0a7adc8d-b561-4f81-a8f2-ec07b5d54955",
	"targetsWithAmountWon" : 
	{
		"Elves_Female_High_Player_4761061e-fc47-00a2-e51d-e15a5a66571d" : 0,
		"S_Player_Karlach_2c76687d-93a2-477b-8b18-8a14b549304c" : 0
	},
	"winners" : 
	[
		"S_Player_Karlach_2c76687d-93a2-477b-8b18-8a14b549304c"
	]
}
17404404 Automatic_Inventory_Manager  [DEBUG] : Chose winner S_Player_Karlach_2c76687d-93a2-477b-8b18-8a14b549304c, new winners table is:
{
	"Elves_Female_High_Player_4761061e-fc47-00a2-e51d-e15a5a66571d" : 0,
	"S_Player_Karlach_2c76687d-93a2-477b-8b18-8a14b549304c" : 1
}
17404410 Automatic_Inventory_Manager  [TRACE] : Winning command: {
	"TargetStat" : "IS_ONE_OF_CLASS_OR_SUBCLASS",
	"TargetSubStat" : "Wizard"
}
```

</details>

</details>

<br/>

<details>
<summary> CLICK HERE FOR THE GIF VERSION OF CREATING THE PRESET </summary>

Right click -> Open in New Tab for better resolution

![Gif of creating the filter](./resources/Guide%205/Creating%20the%20Javelin%20Filter.gif)

</details>

</details>

<br/>
Relevant Wiki Sections:

- [Configurations](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#available-configurations)
- [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder)
- [Adding Custom Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#adding-custom-presets)
- [Customizing Preset Loading](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#customizing-preset-loading)
- [Compare Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#comparestrategy)

<br/>

# 6 (Future Guide): I want all Healing Potions to go to Karlach, only using AIM's defaults if she isn't in my party

<br/>
Relevant Wiki Sections:

- [Configurations](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#available-configurations)
- [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder)
- [Adding Custom Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#adding-custom-presets)
- [Customizing Preset Loading](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#customizing-preset-loading)
- [Target Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#targetfilters)
- [Compare Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#comparestrategy)

<br/>

# 7 (Future Guide): I want all Healing Items to go to my melee classes, without using any of AIM's defaults

<br/>
Relevant Wiki Sections:

- [Configurations](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#available-configurations)
- [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder)
- [Adding Custom Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#adding-custom-presets)
- [Compare Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#comparestrategy)
- [PreFilters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#prefilters)
- [Customizing Stack Amount Calculations](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#customizing-how-stack_amount-is-calculated)

<br/>
