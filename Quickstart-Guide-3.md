# 3: I want to understand why my healing potions got distributed the way they were

Relevant Wiki Sections:

- [Configurations](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#available-configurations)
- [Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#filters)
- [PreFilters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#prefilters)

---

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

<br/>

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

<br/>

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

<br/>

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

<br/>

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
