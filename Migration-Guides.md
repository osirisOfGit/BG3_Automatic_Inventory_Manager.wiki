# 1.x -> 2.0.0

AIM will handle updating your `config.json` and filters to the latest values and structures (e.g. renaming `Modifiers` to `PreFilters`) when you load a save after installing the new version.

During this upgrade, AIM will inspect the `FILTERS_DIR` and `FILTER_TABLES` configuration properties to determine which existing ItemFilterMaps to preserve by creating a new preset, `AIM-Migrated-Custom-Filter-Preset`. If you have customizations and want them to be preserved, ensure that these two values correctly point to all the ItemFilterMaps you care about - after loading a save, this preset should be created and set as the sole active preset, allowing you to delete the `filters/` directory and rename the new preset as you want (see [wiki/Configurations#presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#presets) for a more in-depth explanation).

If you don't have or don't care about preserving your existing customizations, you can delete the whole `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager` folder and load up a game - AIM will regenerate everything and set its preset, `Automatic_Inventory_Manager-All-Defaults` as the active preset.

See https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/blob/master/CHANGELOG.md for a high-level view of all the changes. 