# ItemFilterMaps

Each directory in `{PRESETS.PRESET_DIR}/{Preset Name}/` contains one or more .json file(s) representing Lua tables (known internally as ItemFilterMaps) with the following structure:

```json
{
  "ITEM_KEY": {
    "ItemFilter": {
      "Filters" : [
        { Filter }
      ],
      "PreFilters": [
        { PreFilter}
      ]
  }
}
```

Each file name represents a different category of criteria used to identify an item that can be processed by a FilterProcessor - for example, Tags.json represents Ext.Entity.Tags values (in their human readable, case-sensitive, forms, AIM translates to the GUID during processing) that an item must have to be processed, and Weapons.json is for items that `Osi.IsWeapon` returns `1` for.

One item can have applicable ItemFilters in multiple files - they will be merged together according to priority.

This is done for the following reasons:

- Granular application - Allows the mod user to identify which categories of ItemFilterMaps they want to use from a given Preset, instead of being forced to accept the whole thing or delete parts manually (this will be improved in a future enhancement, allowing users to either use entire files as an ItemFilterMap, or put multiple ItemFilterMaps in one JSON file which will allow for more arbitrary categorization)
- Efficiency - we can create conditional ItemFilter lookups that inspect the item being sorted and determine if there's any chance of finding an appropriate ItemFilter in a given ItemFilterMap - for example, we can use `Osi.IsWeapon` to see if we should be looking the `Weapons` ItemFilterMap
- Granular Wildcards - thanks to the same conditional ItemFilter lookups, we can add filters that apply to that entire category of items without risking applying it to _every_ item via the ItemFilter key `ALL`. An example being the `presets\Automatic_Inventory_Manager-All-Defaults\Weapons.json` using the below to apply those filters to all weapons, but not all equipment (`presets\Automatic_Inventory_Manager-All-Defaults\Equipment.json`)

```json
"ALL" : 
{
    "Filters" : 
    {
        "100" : 
        {
            "CompareStrategy" : "HIGHER",
            "TargetStat" : "WEAPON_ABILITY"
        },
        "101" : 
        {
            "CompareStrategy" : "HIGHER",
            "TargetStat" : "WEAPON_SCORE"
        },
        "99" : 
        {
            "TargetStat" : "HAS_TYPE_EQUIPPED"
        }
    }
}
```

## Creating Custom ItemFilterMaps

Mod Users are unable to create custom ItemFilterMaps that do not use keys already known by AIM or a third-party mod using AIM's API, as AIM would not know what aspect of the item to use to perform the lookup (i.e. tag, itemUUID, rootTemplateUUID) - therefore, in order to create a new ItemFilterMap key, AIM's API must be used - refer to [the sample mod's _CustomItemFilterMap.lua file](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/blob/master/Example/Mods/Mod_Using_AIM/ScriptExtender/Lua/_CustomItemFilterMap.lua)

Mod Users can create their own ItemFilterMaps using existing keys, however. The following keys are known by AIM natively (case-sensitive) - refer to any third-party mod's documentation for their supported keys:

- Run on every item:
  - Tags, using `Ext.Entity.Tag.Tags` and translated from Human Readable (e.g. `CONSUMABLE`) to UUID via `Ext.StaticData`.
  - Roots, using the rootTemplate GUIDSTRING
  - RootPartial, leverages Lua's string.find on the rootTemplate GUIDSTRING (for those items that all belong to one category, but don't have a Tag or other Entity value to identify them as such, e.g. Books (WHY DO BOOKS AND SCROLLS HAVE THE SAME TAGS LARIAN щ(゜ロ゜щ))
- Conditional
  - Weapons, using `Osi.IsWeapon`
  - Equipment, using `Osi.IsEquipable`

# ItemFilters

An ItemFilter is a table that represents all the instructions that the FilterProcessors must process to determine the correct target. AIM implements the following instructions

## Filters

A list, ordered in priority with 1 being the highest priority, of instructions that "filter" down the set of possible targets down to the lowest possible amount.

After each filter is evaluated, if there's more than one possible target still leftover, then the next filter will be processed. If all filters have been processed and there's still more than one possible target, a random target will be chosen.

The filter priority can be arbitrarily high, to communicate that a given filter should be considered after any other filters found in different ItemFilters. For example, Tags contains the entry `CONSUMABLE` which has a CompareFilter for `STACK_AMOUNT` set at priority 99, and the entry `HEALING_POTION` with two CompareFilters at priorities 1 and 2 - that way, all healing potions, which have both tags, only execute the `CONSUMABLE` filter if the `HEALING_POTION` filters can't isolate a single target.

There are two variations of Filters that are currently implemented:

### Compare Filters

Inspects and compares the value of a specific stat on the eligible party members, using the Compare Strategy to determine the "winner"

#### CompareStrategy

Can be `LOWER` or `HIGHER`

#### TargetStat

| Possible Values            | Description                                                                      | Additional Fields            |
|----------------------------|-----------------------------------------------------------------------------     |------------------------------|
| HEALTH_PERCENTAGE          | Health percentage of the party member                                            | Required: `CompareStrategy`  |
| STACK_AMOUNT               | The amount of **that item's template**, not the original criteria, i.e. tag      | Required: `CompareStrategy`, <br/>Optional: `CalculateStackUsing`, which changes how the stack amount is calculated using any combination of `TAGS`, `ROOTS` (full or partial), `ARMOR_TYPES`, and `EQUIPMENT_TYPES`. See [Customizing how STACK_AMOUNT is calculated](#customizing-how-stack_amount-is-calculated) |
| PROFICIENCY                | As dictated by the item, i.e. SleightOfHand for lockpicks                        | None                         |
| WEAPON_SCORE               | Using Osi.WeaponScore, does some math, I have no idea.                           | Required: `CompareStrategy`  |
| WEAPON_ABILITY             | As dictated by the item, i.e. Strength or Dexterity                              | Required: `CompareStrategy`  |
| HAS_TYPE_EQUIPPED          | Checks if the party member has the same type of weapon/armor/general equipment equipped as the equipment that was picked up| None                         |
| SKILL_TYPE                 | Character skills, such as `SleightOfHand`, `Althetics`, etc.| Required: `TargetSubStat` [(SkillId)](https://github.com/Norbyte/bg3se/blob/main/BG3Extender/IdeHelpers/ExtIdeHelpers.lua#L804)<br/>Required: `CompareStrategy`      |
| ABILITY_STAT               | Character stats, such as `Strength`, `Dexterity`, etc.| Required: `TargetSubStat` [(AbilityId)](https://github.com/Norbyte/bg3se/blob/main/BG3Extender/IdeHelpers/ExtIdeHelpers.lua#L684)<br/>Required: `CompareStrategy`    |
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

##### Customizing how STACK_AMOUNT is calculated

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

### TargetFilters

Used to identify one specific target to send the item to - this can be the original party member that picked up the item, a different party member, the camp chest, or a container, but not a character that isn't in the active party.

| Possible Keys   | Possible Values  | Notes |
|--------------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|
| RespectEligibility | - `true`<br/>- `false` (default) | RespectEligibility only applies to targets that are party members. If set to 'true', it prevents AIM from sending to targets that were pre-filtered, i.e. by the STACK_LIMIT modifier. (See [respectEligibility section](#respecteligibility) below) |
| Target             | - `originalTarget` (that picked up the item)<br/>- GUIDSTRING of the target<br/>- `camp`| GUIDSTRING represents a party member, i.e. `S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12`, or container |

For example, `presets\Automatic_Inventory_Manager-All-Defaults\Tags.json` contains the following entries:

```json
"CAMPSUPPLIES" : 
{
    "Filters" : 
    [
        {
            "Target" : "camp"
        }
    ]
}
```

When any item with the tag `CAMPSUPPLIES` is processed, it will be sent straight to the camp chest, no further evaluation needed.

Alternatively, you could do something like:

```json
"SCROLL" : 
{
    "Filters" : 
    [
        {
            "CompareStrategy" : "HIGHER",
            "TargetStat" : "STACK_AMOUNT"
        },
        {
            "Target" : "originalTarget"
        }
    ]
},
```

This way, when any item with the tag `SCROLL` is processed, it will first be run through the CompareFilter for `STACK_AMOUNT`, and if multiple party members hold the same amount of the scroll, or if nobody currently has this scroll in their inventory, then the character that originally picked up the item will be chosen (this is done to prevent the user from having to search for the scroll if nobody currently has one in their inventory)

#### RespectEligibility

If you want a targetFilter that sends any items with the root `ALCH_Solution_Elixir_Meditation_Greater_8c7656f5-507a-4cee-8e15-320c968539f0` to either Shadowheart or the party member with the lowest stack, with a stack limit prefilter, that would look like

```json
"ALCH_Solution_Elixir_Meditation_Greater_8c7656f5-507a-4cee-8e15-320c968539f0" : 
{
   "PreFilters" : 
   {
       "STACK_LIMIT" : 2
   },
   "Filters" : 
   {
       "1": {
           "Target" : "S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679",
           "RespectEligibility": "true"
       },
       "2": {
           "CompareStrategy" : "LOWER",
           "TargetStat" : "STACK_AMOUNT"
       },
   }
},
```

The inclusion of `RespectEligibility` makes it so Shadowheart is no longer the sole recipient of the item after she receives 2 of them, spreading them out across the rest of the party until everyone has 2, at which point she will start receiving them again. If you remove `RespectEligibility`, Shadowheart will always receive the item, no matter what.  

### Customizing Filters

Mod users can only use the provided filter fields and values provided above - otherwise AIM wouldn't know how to process them; however, new FilterProcessors (either with entirely new fields, or new TargetStats for CompareFilters) can be added by third-party mods via AIM's API - see the [Sample Mod's _CustomFilters.lua file](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/blob/master/Example/Mods/Mod_Using_AIM/ScriptExtender/Lua/_CustomFilters.lua)

## PreFilters

These serve as Filters that pre-filter out partyMembers before the Filters are executed. There are two kinds of PreFilters:

- Per-Stack - executes before the entire stack of items are processed, as the result wouldn't change between items in the stack
  - `EXCLUDE_PARTY_MEMBERS` - list of party members to exclude from processing. AIM only filters out active party members, so you can specify inactive ones without affecting the result
  - `EXCLUDE_CLASSES_AND_SUBCLASSES` - single string or array - check your EntityPropertyRecorder for values
- Per-Item - executes on each item on the stack, as the result could change between each iteration
  - `ENCUMBRANCE` - automatically applied to every ItemFilter, will filter out each party member that would enter the Encumbered state if they receive the item.
  - `STACK_LIMIT` - Filters out any party members that have the specified amount or more of the item in their inventory

If any PreFilter filters out all eligible party members, then the result will be ignored and the last state used.

Sample:

```json
"HEALING_POTION" : 
{
  "Filters" : [...],
  "PreFilters" : 
  {
    "STACK_LIMIT" : 2,
    "EXCLUDE_PARTY_MEMBERS": ["S_Player_Laezel_58a69333-40bf-8358-1d17-fff240d7fb12", "S_Player_ShadowHeart_3ed74f06-3c60-42dc-83f6-f034cb47c679"]
  }
},

```

### Customizing PreFilters

Custom Per-Stack and Per-Item PreFilters can be added by mods via AIM's API - see [the Sample Mod's _CustomPrefilters.lua file](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/blob/master/Example/Mods/Mod_Using_AIM/ScriptExtender/Lua/_CustomPreFilters.lua)
