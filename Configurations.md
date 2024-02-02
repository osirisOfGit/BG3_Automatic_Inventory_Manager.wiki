# Available Configurations

| Property Name (case sensitive) | value(s) | default | 
|--------------|-----------|-----------|
| ENABLED | 0 for disabled, 1 for enabled. Just disables the processing and tagging of items, configs will still be processed and synced (see SYNC_* properties) | 1 |
| FILTERS_DIR | specifies where the itemMap json files should live relative to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager` - allows you to create multiple folders for different sets of filters if desired. Future enhancements will make use of this config to create multiple presets of filters | `filters` |
| FILTER_TABLES | array of files in `filters\` to load - case-sensitive. Leave off the .json. If creating a new ItemMap file without registering it through the API (so just adding the .json to the directory), it needs to be added here to be picked up. Any itemMaps added through the API will be automatically added. | `["Equipment", "Roots", "Weapons", "RootPartial", "Tags" ]`|
| LOG_LEVEL | `TRACE = 5, DEBUG = 4, INFO = 3, WARNING = 2, ERROR = 1, OFF = 0` <br/>---<br/>HIGHLY recommended to leave at INFO or below, as writing logs is extremely performance intensive and if you have any items with stack counts in the hundreds or thousands, like gold, it will appear as though your game is frozen. Only increase this if you're actively debugging an issue for a select item.<br/>---<br/>Any logs above INFO level (debug/trace) will not be logged to console, and will only be sent to the log.txt, due to the sheer amount of information.| 3 |
| RESET_CONFIGS | `1` if you want to completely reinitialize, as if you had deleted the folder (but doesn't wipe out mod-added `filters\` files | 0 |
| SORT_ITEMS_ON_FIRST_LOAD | `1` if you want to execute items when you load a campaign that hasn't had its items procesed by AIM yet - once a campaign has been processed and saved, a PersistentVar will be used to prevent re-processing on every load afterwards<br/>`0` otherwise | 1 |
| SORT_ITEMS_DURING_COMBAT | `1` if you want any items that you pick up while combat is active to be sorted<br/>`0` otherwise. Example of this being helpful is if you're forceably disarmed and don't want the weapon to be sorted when you pick it up | 0 |
| SORT_CONSUMABLE_ITEMS_ON_USE_DURING_COMBAT | `1` if you want any items that you use while combat is active, and that have the `CONSUMABLE` TAG, to be sorted.<br/>`0` otherwise | 0 |
| PRESETS | See https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#customizing-preset-loading | - ACTIVE_PRESETS: `{}` <br/> - FILTERS_PRESETS: `{}` (populated at runtime by AIM) <br/> - PRESETS_DIR: `"presets"`|

# Presets
Version 2.0.0 introduces the concepts of Presets - groups of ItemFilterMaps that can be selectively merged together to form your ideal configuration for whatever game you're playing.

From the Mod User's perspective, there are three categories of Presets:
- Default Presets created by AIM
- Presets created by third-party mods
- Presets created by the mod user

## Preset Customization (or lack thereof)

Only presets created by the user themselves can/should be customized - any presets added by mods, including the AIM defaults, are intended to be controlled entirely by the mod that added them, to ensure mod users can get the latest updates without fear of losing any customizations (as merging in these tables would be heinously complicated and destructively error-prone). AIM will reinitialize its default presets on every save load - when third-party mods reinitialize theirs is up to them.

### Customizing Preset Loading

To help compensate for the lack of customizability, Mod Users are not only able to specify which presets to load, but which ItemFilterMaps from that preset to load. This is done through the following configuration properties, grouped under the PRESET configuration:

| Property Name (case sensitive) | Description | AIM Interactions| 
|--------------|-----------|-----------|
| PRESETS_DIR | Represents the directory where all presets live. Can't think of a valid reason to change this, but exposing anyway. Defaults to `presets` | AIM will not overwrite this value once it's been initialized |
| FILTERS_PRESETS | Documents the known presets and all ItemFilterMaps that are registered to that preset (corresponding to the .json files within that preset's directory) | Any mod-added presets (including AIM defaults) can and will be completely overwritten by AIM at any point - no customizations will be preserved. Any user-added presets will be preserved under all circumstances (unless the provided JSON is invalid and can't be read) |
| ACTIVE_FILTERS | Documents which presets and which of their associated ItemFilterMaps to load - order matters, and any presets specified earlier in the list will be given higher priority if any filters are duplicated. More info below. | AIM will not overwrite this value after it has been initialized - will default to `AIM-Migrated-Custom-Filter-Preset` if a 1.x `filters/` directory has been migrated, otherwise `Automatic_Inventory_Manager-All-Defaults` |

## Adding Custom Presets
