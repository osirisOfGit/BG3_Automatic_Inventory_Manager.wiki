# 4: I want AIM's Defaults for Healing Potions, but I never want it to sort Greater Healing Potions for me

Relevant wiki sections:

- [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder)
- [Configuration](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations)
- [ItemBlackList](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#blacklisting-items)

---

In order to accomplish this, we'll be adding the Greater Healing Potion RootTemplate to AIM's [ItemBlackList](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#blacklisting-items)
, so before we get started, we need to identify what the RootTemplate of this item is.

The preferred way is to use the [Entity Property Recorder](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder), as that will tell us exactly what the template is
just by using the game.

<details>
<summary> CLICK HERE FOR USING THE ENTITY PROPERTY RECORDER </summary>

1. Go to `%localappdata%\Larian Studios\Baldur's Gate 3\Script Extender\Automatic_Inventory_Manager`
2. Open the `config.json` and change `"RECORD_APPLICABLE_ENTITY_PROPS" : 0,` to `"RECORD_APPLICABLE_ENTITY_PROPS" : 1,`, save the file and (re)load your save
	1. An alternative to reloading your save is to execute the `reset` command in the [ScriptExtender console](https://github.com/Norbyte/bg3se), if you have it enabled (the gif below shows this method)
3. Drop the Greater Healing Potion from your inventory, then pick it up again. The `RecordedEntityProperties.json` file will now be created in the same directory as the config.json and log.txt
4. Open the `RecordedEntityProperties.json` file - you'll see the following entry now:

```json
{
	"CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20" : 
	{
		"Automatic_Inventory_Manager" : 
		{
			"Tags" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Tags"
					]
				},
				"Value" : 
				[
					"OBJ_TINY_SPIN",
					"SHOPTRIGGER_FOR_SALE",
					"DRINK",
					"CONSUMABLE",
					"POTION",
					"ALCH_SOLUTION_POTION",
					"ALCH_SOLUTION",
					"HEALING_POTION",
					"AI_THROWITEM",
					"WEIGHT_TINY"
				]
			},
			"uuid" : 
			{
				"Can Be Applied To" : 
				{
					"FilterFields" : 
					[
						"Key",
						"CalculateStackUsing"
					],
					"ItemFilterFields" : 
					[
						"Filters"
					],
					"ItemFilterMaps" : 
					[
						"Roots",
						"RootPartial"
					]
				},
				"Value" : "CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20"
			}
		}
	}
}
```

The [Entity Property Recorder Wiki Section](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder) explains how to read this file -
for the purposes of this guide, we can either take the `"Value"` of the `"uuid"` section, or just the key of the whole entry, `"CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20"` - they're the same value, the RootTemplate GUIDSTRING.

<details>
<summary> CLICK HERE TO SEE THE GIF OF ENABLING THE ENTITY PROPERTY RECORDER </summary>

Right click -> Open in new tab for better resolution

![Gif of enabling the Entity Property Recorder](./resources/Guide%204/Using%20the%20Entity%20Property%20Recorder.gif)

</details>

</details>

<br/>

But what if we don't have a Greater Healing Potion in our inventory? We could just google the RootTemplate, that information is probably out there - alternatively, we could try looking it up using the most excellent [Modders MultiTool Game Explorer](https://github.com/ShinyHobo/BG3-Modders-Multitool/wiki/GameObject-Explorer)
Personally, this is a last resort since the game files aren't really meant for this kind of lookup, so it can be hard to know what to search for, but it can work for the more basic items.

<details>
<summary> CLICK HERE TO SEE HOW TO USE THE MULTITOOL GAME EXPLORER </summary>

1. Follow <https://github.com/ShinyHobo/BG3-Modders-Multitool/wiki/GameObject-Explorer> to open the Game Object Explorer
1. Select the `item` dropdown and search for `Greater Healing`
1. Click on the `(+)` icon next to the `CONS_Potion_Healing_A_Greater` entry

Comparing this to the Entity Property Recorder, we can see that the `Name` field represents the `String` portion of the GUIDSTRING, and the `MapKey` represents the `GUID` portion.

![Screenshot comparing GameObjectExplorer to EntityPropertyRecorder](./resources/Guide%204/GameObjectExplorer.png)

We can combine the two together, making `CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20` (don't forget the `_` between the String and the GUID)

<details>
<summary> CLICK HERE TO SEE THE GIF OF USING THE GAME OBJECT EXPLORER </summary>

Right click -> Open in new tab for better resolution

![Gif of using the game object explorer](./resources/Guide%204/Using%20the%20Game%20Object%20Explorer.gif)

</details>

</details>

<br/>

Now that we have our Root, `CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20`, we'll do the following:

1. Open the `ItemBlackList.json`
2. Change the `RootTemplates` section to:

```json
	"RootTemplates" : 
	[
		"FOCUSLODESTONES",
		"TMOG",
		"FallenStar_Wifi_",
		"CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20"
	],
```

We can either use the whole Root GUIDSTRING here, or just part of it - AIM supports partial lookups (and is always case-insensitive), but full string matches are marginally faster and much more explicit (in case someone decides to mod in a RootTemplate that shares the same String, but has a different GUID for some reason), so we'll just go with that.

Why not the Items section? That's for Entity GUIDSTRINGs - that's more for Unique items that don't have dynamic GUIDSTRINGs, and you don't want to blacklist every item with the same Root for whatever reason. 99.99% of the time, you don't have a reason to use this.

3. (Re)load your save, or reset via the SE console
4. Drop the item, pick it up again - you'll see an info log for this now!
5. If you enabled the EntityPropertyRecorder, you'll probably want to disable it - it can have a meaningful performance impact when dealing with a lot of items in a short amount of time, so if you're not using it, it's better to just disable it.

`5729127 Automatic_Inventory_Manager  [INFO] : RootTemplate CONS_Potion_Healing_A_Greater_e3b95c96-dc26-40fe-bfc0-baa05e1abd20 was found in the blacklist!`

<details>
<summary> CLICK HERE TO SEE THE GIF OF MODIFYING THE ITEMBLACKLIST </summary>

Right click -> Open in new tab for better resolution

![Gif of modifying the ItemBlackList](./resources/Guide%204/Modifying%20the%20ItemBlackList.gif)

</details>
