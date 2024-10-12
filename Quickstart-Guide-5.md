# I want Javelins to go to my Wizard if nobody else has a Javelin equipped, in their inventory, or is Proficient with it, reusing AIM's defaults

Relevant Wiki Sections:

- [Configurations](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#available-configurations)
- [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder)
- [Adding Custom Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#adding-custom-presets)
- [Customizing Preset Loading](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#customizing-preset-loading)
- [Compare Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#comparestrategy)

---

Here's where we create our first [ItemFilter](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfilters)!

<details>
<summary> Part 1: Getting the Item information we need to make our ItemFilter </summary>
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

<br/>

<details>
<summary> Part 2: Understanding AIM's Default Filters and how our ItemFilter should be defined </summary>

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

Each of these files represents an [ItemFilterMap](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps), which is a collection of [ItemFilters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfilters) that are mapped to Keys - the Keys that can be used are detailed by EPR. In this case, as revealed by EPR in Part 1, `Javelin` can be used as a key in the `Equipment` and `Weapons` ItemFilterMaps.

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

<br/>

<details>
<summary> Part 3: Constructing our Preset and ItemFilterMap </summary>

In order to implement our ItemFilter, we need to create our own Preset first, as explained by the [Presets Wiki](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#presets) and [Adding Custom Presets Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#adding-custom-presets). This is a fairly simple process:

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

5. Lets go ahead and actually construct our ItemFilter now, per the specification of:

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

we could also do `"TargetSubStat": [ "Wizard" ]`, as specified by [the TargetStat definition](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#targetstat), but since we're only specifying one value, it doesn't matter. If we were doing `Wizard` and, say, `Barbarian`, we would _have_ to do `"TargetSubStat": [ "Wizard", "Barbarian" ]`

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
