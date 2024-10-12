# TargetFilters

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
}
```

This way, when any item with the tag `SCROLL` is processed, it will first be run through the CompareFilter for `STACK_AMOUNT`, and if multiple party members hold the same amount of the scroll, or if nobody currently has this scroll in their inventory, then the character that originally picked up the item will be chosen (this is done to prevent the user from having to search for the scroll if nobody currently has one in their inventory)

## RespectEligibility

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
        }
    }
}
```

The inclusion of `RespectEligibility` makes it so Shadowheart is no longer the sole recipient of the item after she receives 2 of them, spreading them out across the rest of the party until everyone has 2, at which point she will start receiving them again. If you remove `RespectEligibility`, Shadowheart will always receive the item, no matter what.  
