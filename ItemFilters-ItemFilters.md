# ItemFilters

Every Key within an ItemFilterMap contains a list of "Filters", ordered in priority with 1 being the highest priority, which are instructions that determine which party member(s) are eligible to receieve the item based on the item's or party member's attributes/stats, and "PreFilters", which filter out party members that shouldn't be eligible to receieve the item regardless of whether or not they would pass the Filter(s). ItemFilters use the following JSON Schemas:

```json
KEY: 
{
    "Filters":
    {
        PRIORITY:
        {
            COMPARE OR TARGET FILTER
        }
    },
    "PreFilters" :
    {
        ONE-TO-MANY PREFILTERS
    }
}
```

or

```json
KEY: 
{
    "Filters":
    [
        {
            COMPARE OR TARGET FILTER
        }
    ],
    "PreFilters" :
    {
        ONE-TO-MANY PREFILTERS
    }
}
```

if your filter priorities start at 1 and increase sequentially. ItemFilters can contain any combination of Compare or Target Filters, although see [Target Filters](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/ItemFilters-TargetFilters) for nuances of this behavior.

<details>
<summary> Click here to see examples </summary>

<br/>

This is an ItemFilter from the `Equipment.json` ItemFilterMap, with arbitrarily high priorities:

```json
    "ALL" : 
    {
        "Filters" : 
        {
            "50" : 
            {
                "TargetStat" : "HAS_TYPE_EQUIPPED"
            },
            "51" : 
            {
                "CompareStrategy" : "HIGHER",
                "TargetStat" : "STACK_AMOUNT"
            },
            "52" : 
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
            "53" : 
            {
                "TargetStat" : "PROFICIENCY"
            }
        }
    }
```

This is an example from the `Tags.json` ItemFilterMap, with sequential priorities:

```json
    "HEALING_POTION" : 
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
            }
        ],
        "PreFilters" : 
        {
            "STACK_LIMIT" : 2
        }
    },
```

</details>

<br/>

The filter priority can be arbitrarily high, to communicate that a given filter should be considered after any other filters found in different ItemFilters. For example, Tags contains the entry `CONSUMABLE` which has a CompareFilter for `STACK_AMOUNT` set at priority 99, and the entry `HEALING_POTION` with two CompareFilters at priorities 1 and 2 - that way, all healing potions, which have both tags, only execute the `CONSUMABLE` filter if the `HEALING_POTION` filters can't isolate a single target.

After each filter is evaluated, if there's more than one possible target still leftover, then the next filter will be processed. If all filters have been processed and there's still more than one possible target, a random target will be chosen from that filtered list - if all party members have been filtered out, then a random party member will be chosen.
