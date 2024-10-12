# Compare Filters

Inspects and compares the value of a specific stat on the eligible party members, using the Compare Strategy to determine the "winner"

## CompareStrategy

Can be `LOWER` or `HIGHER`

## TargetStat

| Supported Values            | Description                                                                      | Additional Fields            |
|----------------------------|-----------------------------------------------------------------------------     |------------------------------|
| HEALTH_PERCENTAGE          | Health percentage of the party member                                            | Required: `CompareStrategy`  |
| STACK_AMOUNT               | The amount of **that item's template**, not the original criteria, i.e. tag      | Required: `CompareStrategy`, <br/>Optional: `CalculateStackUsing`, which changes how the stack amount is calculated using any combination of `TAGS`, `ROOTS` (full or partial), `ARMOR_TYPES`, and `EQUIPMENT_TYPES`. See [Customizing how STACK_AMOUNT is calculated](#customizing-how-stack_amount-is-calculated) |
| PROFICIENCY                | As dictated by the item, i.e. SleightOfHand for lockpicks                        | None                         |
| WEAPON_SCORE               | Using Osi.WeaponScore, does some math, I have no idea.                           | Required: `CompareStrategy`  |
| WEAPON_ABILITY             | As dictated by the item, i.e. Strength or Dexterity                              | Required: `CompareStrategy`  |
| HAS_TYPE_EQUIPPED          | Checks if the party member has the same type of weapon/armor/general equipment equipped as the equipment that was picked up| None                         |
| SKILL_TYPE                 | Character skills, such as `SleightOfHand`, `Althetics`, etc.| Required: `TargetSubStat` [(SkillId)](https://github.com/Norbyte/bg3se/blob/952a11388cb96276dcda0d6593cb0e8f155c0fb0/BG3Extender/IdeHelpers/ExtIdeHelpers.lua#L897)<br/>Required: `CompareStrategy`      |
| ABILITY_STAT               | Character stats, such as `Strength`, `Dexterity`, etc.| Required: `TargetSubStat` [(AbilityId)](https://github.com/Norbyte/bg3se/blob/952a11388cb96276dcda0d6593cb0e8f155c0fb0/BG3Extender/IdeHelpers/ExtIdeHelpers.lua#L775)<br/>Required: `CompareStrategy`    |
| ARMOR_CLASS                | Armor class of the party member                                             | Required: `CompareStrategy`       |
| IS_ONE_OF_CLASS_OR_SUBCLASS| Does what you think                                     | Required: `TargetSubStat` - accepts `"a single value"` or a `["Array", "Of", "Values"]`. Heavily recommend using [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder) to identify the values for this                        |

For example, `presets\Automatic_Inventory_Manager-All-Defaults\Tags.json` contains the following entry:

```json
"LOCKPICKS" : 
{
	"Filters" : 
	{
		"1" : 
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "SKILL_TYPE",
			"TargetSubStat" : "SleightOfHand"
		},
		"2" : 
		{
			"CompareStrategy" : "HIGHER",
			"TargetStat" : "STACK_AMOUNT"
		}
	}
},
```

This uses two CompareFilters: the highest priority is Skill Type, the second highest is Stack Amount. When an item using the `LOCKPICKS` tag is picked up, it will be processed by a FilterProcessor using this filter, which will first find the party member(s) with the highest SleightOfHand skill value - if multiple party members have the same highest value, then the amount of lockpicks in each party member's inventory will be compared and a winner chosen based on that.

So if your party is set up as follows:

| Party Member | Sleight Of Hand Skill | Number of Lockpicks in Inventory |
|--------------|-----------------------|----------------------------------|
| Lae'Zel | 10 | 0 |
| Tav | 14 | 0 |
| Astarian | 22 | 10 |
| Shadowheart | 22 | 0 |

Then Astarian and Shadowheart will pass the SKILL_TYPE filter, but only Astarian will pass the STACK_AMOUNT filter, causing Astarian to receive the item.

If Shadowheart and Astarian both had 10 lockpicks in their inventory, one of them would be randomly chosen.
</details>

### Customizing how STACK_AMOUNT is calculated

By default, `STACK_AMOUNT` filters calculate the stack amount by the item's RootTemplate, which means if you pick up a Small Healing Potion, AIM will only count the number of Small Healing potions in each character's inventory. If you want to change this behavior to say "Count all items with the HEALING_POTION tag and all Goodberries", then you could do the following:

```json
Tags.json 

"HEALING_POTION" : 
{
	"Filters" : 
	{
		"1" : 
		{
			"CalculateStackUsing" : 
			{
				"TAGS" : 
				[
					"HEALING_POTION"
				],
				"ROOTS" : 
				[
					"UNI_CONS_Goodberry"
				]
			},
			"CompareStrategy" : "LOWER",
			"TargetStat" : "STACK_AMOUNT"
		}
	}
},
```

This calculation will respect the ItemBlackList, but not the ContainerRoots section in the [ItemBlackList](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#blacklisting-items) - meaning, if you blacklist all items with the `FallenStar_Wifi_` RootTemplate, they won't be included in the calculation,
but if you only blacklist the container `"CONT_ISF_Container"` and not `FallenStar_Wifi_`, and the wifi potions are inside the ISF container, they will still be counted.
This behavior can be toggled via the [RESPECT_CONTAINER_BLACKLIST_FOR_CUSTOM_STACK_CALCULATIONS configuration property](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#available-configurations)

`EQUIPMENT_TYPES` and `ARMOR_TYPES` also supports the value `SELF`, to say "Use the equipment type of the item being processed to calculate the stack amount" - An example of this is in `presets\Automatic_Inventory_Manager-All-Defaults\Weapons.json`

`TAGS` and `ROOTS` don't support `SELF`, as `TAGS` have multiple, often generic values, and self `ROOTS` is already used when CalculateStackUsing isn't specified, so you can just make multiple filters. Check out `presets\Automatic_Inventory_Manager-All-Defaults\Tags.json` for examples.

Keep in mind, Weapon and Armor types are pretty granular in this game - Spears are different from Javelins, and Chain Shirt is different from Scale Mail which is different from Half Plate. This is annoying or helpful depending on the nuances of each particular piece of equipment (metal vs non-metal for example).
Grouping together similar types of armor/equipment will require more granular filters based on the relevant types, so that implementation is left to the user as it's fairly subjective depending on the playstyle. An example would be:

```json
Equipment.json

{
	"ChainShirt" : 
	{
		"Filters" : 
		{
			"1" : 
			{
				"CalculateStackUsing" : 
				{
					"ARMOR_TYPES" : 
					[
						"SELF", "ScaleMail", "HalfPlate"
					]
				},
				"CompareStrategy" : "HIGHER",
				"TargetStat" : "STACK_AMOUNT"
			}
		}
	}
}
```

but identical filters would need to be set up for ScaleMail and HalfPlate

## Adding new Filter types

Mod users can only use the provided filter fields and values provided above - otherwise AIM wouldn't know how to process them; however, new FilterProcessors (either with entirely new fields, or new TargetStats for CompareFilters) can be added by third-party mods via AIM's API - see the [Sample Mod's _CustomFilters.lua file](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/blob/master/Example/Mods/Mod_Using_AIM/ScriptExtender/Lua/_CustomFilters.lua)
