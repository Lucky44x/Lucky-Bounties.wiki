This is a collection of things related to the configuration of the plugin

# Json-GUIs
The GUIs in LuckyBounties are (from v3.0 upwards) based on JSON. This means, you have absolute freedom over how the plugin'S GUIs look
## General Info on GUI Settings
Most of the settings are in String form, except slot-numbers and size
You should leave certain things like they are, for example the settings which contain the word "tag" are directly related to code and shouldn't be changed
When setting text like in fields named title or name, you can use "LANG:" as a prefix. The plugin will autmatically try to search for the corresponding LANG entry

## General Settings
* `title`: the title of the GUI
* `type`: the Inventory type. Only CHEST, DROPPER, DISPENSER are currently tested ANVIL is risky and the stabillity of others is unknown, keep that in mind
* `size` (WHEN `type` = CHEST): the size of the inventory... only does something when type = CHEST
* `backfill`: the item used as the background

The general GUI Structure might look like this:
```JSON
{
    "title": "LANG:GUI-bounties-list",
    "type": "CHEST",
    "size": 54,
    "backfill": "backgroundItem",
    "slots":[],
    "items":[],
    "other":[]
}
```

***

## Slots
* `slot`: the slot of the invnetory which is meant
* `item`: the item which should be placed into this slot
* `button-tag` (DO NOT TOUCH): the code related tag of the function being executed when item is clicked
* `condition` (DO NOT TOUCH, OPTIONAL): the code related tag of the condition that has to be true for this slot to appear
* `unlocked` (OPTIONAL): true or false, specifies if this Slot should be interactable (items can be put in and taken out)
* `slot-tag` (DO NOT TOUCH, OPTIONAL): the tag by which this slot is identified in code

A Slot-Json-Element might look like this:
```JSON
{
    "slot": 4,
    "item": "_CLEAR",
    "unlocked": true,
    "slot-tag": "BountyItem"
}
```

***

## Items
Items are created in two ways: in config or by code (tag)
* `name`: The name of the item in the config (referenced by `slots.item` and `backfill`)

### Manual in-config way
* `type`: The Material type of the item
* `title`: The title of the item

A manual Item might look like this:
```JSON
{
    "name": "_CLEAR",
    "type": "AIR"
}
```
or
```JSON
{
    "name": "confirmButton",
    "type": "LIME_STAINED_GLASS_PANE",
    "title": "LANG:button-confirm"
}
```

### Generator-Code out of config way
* `generator-tag` (DO NOT TOUCH): the tag of the generator-function in code

***

## Other
Other refers to special "components" which can be used to do certain things
* `type`: the type of the component (currently available: `fill` and `paged-array`)

### Fill (fills horizontally)
* `item`: the item-name used to fill the area
* `start-slot`: the slot at which the fill starts
* `end-slot`: the slot at which the fill stops

A fill component might look like this:
```JSON
{
    "type": "fill",
    "item": "glassPane",
    "start-slot": 46,
    "end-slot": 52
}
```

### Paged-Array
* `name`: the name of the paged-array
* `generator-tag` (DO NOT TOUCH): the tag of the Item-List generator function in code
* `start-slot`: same as the `fill` definition
* `end-slot`: same as the `fill` definition
* `next-button-tag` (references `slots.button-tag`): Searches for the slot with the buttongtag and uses that slot as the next-page button
* `back-button-tag` (references `slots.button-tag`): Searches for the slot with the buttongtag and uses that slot as the previous-page button
* `slot-button-tag` (DO NOT TOUCH): The code related function tag for the function which handles when a slot of the pagedarray is clicked

A pagedArray might look something like this:
```JSON
{
    "type": "paged-array",
    "name": "bounties-array",
    "generator-tag": "bountyItems",
    "start-slot": 18,
    "end-slot": 44,
    "next-button-tag": "nextPage",
    "back-button-tag": "previousPage",
    "slot-button-tag": "bountyClicked"
}
```