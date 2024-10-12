# Entities

An "Entity" in Baldurs Gate 3 is any character or item in the game that can be interacted with. Basically, if you can do something to it or put it into your inventory, it's an Entity.

## RootTemplate and Entity GUIDSTRINGS

All Entities are primarly identified by two values: The RootTemplate GUIDSTRING and the Entity GUIDSTRING

The RootTemplate is the common definition for a given type of entity - for example, if you have 5 small healing potions in your inventory, they all have the same exact RootTemplate - there's no differences between them. There's only one RootTemplate assigned to any given entity (a RootTemplate can have a RootTemplate, but this is irrelevant in the context of AIM).

A RootTemplate value looks like: `CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab`

This means that the game needs another way to tell the difference between different small healing potions that are loaded into the game, as each entity can have different tags, states, locations, etc - this is done via Entity GUIDSTRINGs.
An entity GUIDSTRING looks like `CONS_Potion_Healing_A_e24631b2-35b9-2e40-dc19-6582e9c398c4`

But wait, they look exactly the same? This is because the GUIDSTRING is made up of two parts: The String (`CONS_Potion_Healing_A_`), and the [GUID](https://en.wikipedia.org/wiki/Universally_unique_identifier) (`e24631b2-35b9-2e40-dc19-6582e9c398c4`).

The RootTemplate for a given entity will always have the same GUIDSTRING - this will never change.

Each Entity for a given RootTemplate will have the same String, but will never have the same GUID as any other Entity with the same RootTemplate - for example, if you have two small healing potions in your inventory, they would look like:

| RootTemplate GUIDSTRING                          | Entity GUIDSTRING                                |
|--------------------------------------------------|--------------------------------------------------|
| `CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab` | `CONS_Potion_Healing_A_e24631b2-35b9-2e40-dc19-6582e9c398c4` |
| `CONS_Potion_Healing_A_d47006e9-8a51-453d-b200-9e0d42e9bbab` | `CONS_Potion_Healing_A_f3b1c4d2-45a1-3e50-ec29-7593e9d398d5` |

Whenever you see the word `ROOT` or `TEMPLATE` in AIM, we're talking about the RootTemplate GUIDSTRING. If you see `ITEM`, we're talking about the Entity GUIDSTRING.

AIM processes Entities, as those are what get added to your inventory, but often evaluates how to sort them based on their RootTemplate.

Ordinarily, the Entity GUIDSTRING is generated when the object is loaded into the game, but some entities in Baldurs Gate can have a predictable Entity GUIDSTRINGs - this happens when the entity is unique (there can only ever be one of them in the game at any point in time), so their GUID is defined in the game files. These entities are few and far between, and rarely matter in the context of AIM, so don't worry about them.

# Entity Property Recorder (EPR)

This a utility built into AIM that can be turned on via the config - see the [Wiki Entry](https://github.com/osirisOfGit/BG3_Automatic_Inventory_Manager/wiki/Configurations#entity-property-recorder) for information on how to turn it on and use this. Most of the guides rely heavily on this (and will show how to reference it), as trying to find Entity information like the RootTemplate, Tags, EquipmentType, etc would be a massive slog and require a lot of interaction with the SE console otherwise.
