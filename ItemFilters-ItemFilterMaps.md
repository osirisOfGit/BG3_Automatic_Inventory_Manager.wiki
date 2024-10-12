# ItemFilterMaps

Each directory in `{PRESETS.PRESET_DIR}/{Preset Name}/` contains one or more .json file(s) representing Lua tables (known internally as ItemFilterMaps). AIM restricts the possible files to the following:

| FileName           | When is this referenced by AIM? | Supported Keys (all are case-insensitive - use [EPR](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder))                                                                 |
|--------------------|---------------------------------|-----------------------------------------------------------------------------|
| `Tags.json`        | For all items        | Human-readable tags - internally references `Ext.Entity.Tag.Tags` to translate from Human Readable (e.g. `CONSUMABLE`) to UUID via `Ext.StaticData` |
| `Roots.json`       | For all items     | Direct rootTemplate of the item - must be a complete match                                           |
| `RootPartial.json` | For all items | Diretct rootTemplate of the item - does partial matches (for those items that all belong to one category, but don't have a Tag or other Entity value to identify them as such, e.g. Books (WHY DO BOOKS AND SCROLLS HAVE THE SAME TAGS LARIAN щ(゜ロ゜щ))) |
| `Weapons.json`     | When the item is a weapon as identified by the game's `Osi.isWeapon` function | `"ALL"`, EquipmentType, Equipable.Slot, RootTemplate                                                        |
| `Equipment.json`   | When the item is equipable as identified by the game's `Osi.isEquipable` function - all weapons are equipment, but not all equipment is a weapon         | `"ALL"`, EquipmentType, ArmorType, Equipable.Slot, RootTemplate                                                     |

One item can have applicable ItemFilters in multiple files - they will be merged together according to priority.

This is done for the following reasons:

- Granular application - Allows the mod user to identify which categories of ItemFilterMaps they want to use from a given Preset, instead of being forced to accept the whole thing or delete parts manually (this will be improved in a future enhancement, allowing users to either use entire files as an ItemFilterMap, or put multiple ItemFilterMaps in one JSON file which will allow for more arbitrary categorization)
- Efficiency - we can create conditional ItemFilter lookups that inspect the item being sorted and determine if there's any chance of finding an appropriate ItemFilter in a given ItemFilterMap - for example, we can use `Osi.IsWeapon` to see if we should be looking the `Weapons` ItemFilterMap
- Granular Wildcards - thanks to the same conditional ItemFilter lookups, we can add filters that apply to that entire category of items without risking applying it to _every_ item via the ItemFilter key `ALL` - this applies to `Equipment` and `Weapons` ItemFilterMaps currently, although similiar behavior can be replicated in the `RootPartial` ItemFilterMap by using `_` as the key.

## Creating Custom ItemFilterMaps

Mod Users are unable to create custom ItemFilterMaps that do not use keys already known by AIM or a third-party mod using AIM's API, as AIM would not know what aspect of the item to use to perform the lookup (i.e. tag, itemUUID, rootTemplateUUID) - therefore, in order to create a new ItemFilterMap key, AIM's API must be used - refer to [the sample mod's _CustomItemFilterMap.lua file](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/blob/master/Example/Mods/Mod_Using_AIM/ScriptExtender/Lua/_CustomItemFilterMap.lua)

Mod Users can create their own ItemFilterMaps using existing keys, however. The following keys are known by AIM natively (case-sensitive) - refer to any third-party mod's documentation for their supported keys:
