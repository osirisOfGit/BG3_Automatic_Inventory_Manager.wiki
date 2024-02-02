Welcome to the BG3_Automatic_Inventory_Manager wiki!

### When?
Items will be processed when being added directly to a party member's inventory - this includes picking up, transferring between party members, pulling out of containers. This does not include items being added to a container in the party member's inventory.

To prevent constant reprocessing, a custom tag, `Public/Automatic_Inventory_Manager/Tags/AIM_PROCESSED.lsx` is added to each item that is evaluated by AIM, regardless of whether it was eligible for sorting. This tag can be cleared by dropping the item, allowing it to be re-processed on pickup. 

Additionally, each item in the party's inventory with the `CONSUMABLE` tag will be re-processed on use when outside of combat by default (set [the SORT_CONSUMABLE_ITEMS_ON_USE_DURING_COMBAT property](SORT_CONSUMABLE_ITEMS_ON_USE_DURING_COMBAT) to change this)
