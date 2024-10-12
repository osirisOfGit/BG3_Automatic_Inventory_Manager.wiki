# 1: I only want AIM to handle Camp Supplies, Books, and Gold

Relevant wiki sections:

- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [Presets](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#presets)

---

This preset will do the following:

- Send all items tagged with `CAMPSUPPLIES` to the camp chest
- Send all items with the word `BOOK` in their Template to the camp chest
- Consolidate all gold picked up by any party member to the party member with the most gold

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` in your text editor
3. Locate the `ACTIVE_PRESETS` section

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
```

4. Replace `Automatic_Inventory_Manager-All-Defaults` with `Automatic_Inventory_Manager-Camp-Gold-Books`

```json
	"PRESETS" : 
	{
		"ACTIVE_PRESETS" : 
		{
			"Automatic_Inventory_Manager-Camp-Gold-Books" : 
			[
				"ALL"
			]
		},
```

5. Save file and (re)load a save
6. Done!

<details>
<summary> CLICK HERE TO SEE GIF VERSION OF INSTRUCTIONS </summary>

Right click -> Open in new tab for better resolution

![Gif showing how to swap to the CAMP_GOLD_BOOKS preset](./resources/Swapping%20to%20CAMP_GOLD_BOOKS%20preset.gif)

</details>
