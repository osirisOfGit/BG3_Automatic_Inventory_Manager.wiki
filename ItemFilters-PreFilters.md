# PreFilters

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

## Customizing PreFilters

Custom Per-Stack and Per-Item PreFilters can be added by mods via AIM's API - see [the Sample Mod's _CustomPrefilters.lua file](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/blob/master/Example/Mods/Mod_Using_AIM/ScriptExtender/Lua/_CustomPreFilters.lua)
