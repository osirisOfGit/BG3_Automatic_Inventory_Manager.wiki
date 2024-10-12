# 2: I want to use the default preset, but only for Weapons and Equipment

Relevant wiki sections:

- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#customizing-preset-loading)
- [ItemFilterMaps](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps)

---

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` in your text editor
3. Locate the `ACTIVE_PRESETS` and the `FILTER_PRESETS` section

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"ALL"
			]
		},
		"FILTERS_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"RootPartial",
				"Roots",
				"Weapons",
				"Tags",
				"Equipment"
			],
```

The `FILTERS_PRESETS` shows all the available presets that can be used (hindsight 20/20 on the naming), and which [ItemFilterMaps](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Customizing-AIM's-Behavior#itemfiltermaps) can be loaded from them. Using the value `ALL` tells AIM that you want every ItemFilterMap within that preset.

4. In the `ACTIVE_PRESETS` section, replace `ALL` with `"Weapons","Equipment"`

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-All-Defaults" : 
			[
				"Weapons",
				"Equipment"
			]
		},
```

5. Save file and (re)load a save
6. Done!

<details>
<summary> CLICK HERE TO SEE GIF VERSION OF INSTRUCTIONS </summary>

Right click -> Open in new tab for better resolution

![Gif showing how to swap to the CAMP_GOLD_BOOKS preset](./resources/Only%20enabling%20default%20WEAPONS%20and%20EQUIPMENT%20ItemFilterMaps.gif)

</details>
