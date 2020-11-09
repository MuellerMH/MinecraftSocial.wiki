# NPC Shops

How do I set up an NPC Shop.

## Setting up the shop

Stand in the game at the position where the NPC should be and give the command

`/shop add NAME PROFESSION`

The NAME is freely selectable, for example wood requirements.
The profession is the appearance of the NPC and can be changed at any time in the database. The value is a number between 0 and 10

Currently available for selection:

```
0: Villager.Profession.ARMORER;
1: Villager.Profession.BUTCHER;
2: Villager.Profession.CARTOGRAPHER;
3: villager.profession.CLERIC;
4: villagers in the FARMER profession
5: FISHERMAN villagers
6: villager.profession.FLETCHER;
7: Villager.profession.LEATHERWORKER;
8: Villager.profession.LIBRARIAN;
9: villager, MASON profession
10 villager.profession.NITWIT;
```

### Moving the dealer

If you want to have the shop at a different position later, you can either change the location in the database or set the NPC to your position in the game with a command.

`/shop move NAME`

The name corresponds to the one above the dealer. This is the name you used when you set it up.

### Delete a dealer

To delete a dealer you can simply delete him from the database or use the InGame command.

`/shop remove NAME`

### Update shop

To update a shop during the game use the InGame command.

`/shop reload NAME`

Alternatively you can reload the plugin with the Minecraft Server command
`/reload`

## Fill shop with goods

The shops can currently only be filled with goods via the database.
To do this, open the MCS_npcshop table and add the list of items for sale in the Items column.

As an example:
[,DIAMOND_AXE:0,DIAMOND_CHESTPLATE:0,DIAMOND_HELMET:0,DIAMOND_HOE:0,DIAMOND_LEGGINGS:0,DIAMOND_SPADE:0,DIAMOND_SWORD:0,GOLD_AXE:0,GOLD_BOOTS:0,GOLD_CHESTPLATE:0,GOLD_HELMET:0,GOLD_HOE:0,GOLD_INGOT:0,GOLD_LEGGINGS: 0,GOLD_NUGGET:0,GOLD_RECORD:0,GOLD_SWORD:0,IRON_AXE:0,IRON_BOOTS:0,IRON_CHESTPLATE:0,IRON_DOOR:0,IRON_HELMET:0,IRON_HOE:0,IRON_INGOT:0,IRON_LEGGINGS:0,IRON_PLATE:0,IRON_SPADE:0,IRON_SWORD:0,IRON_TRAPDOOR:0,STONE_PICKAXE:0].

The number after the double point corresponds to the status of the item. For example, some items can have status 1 and therefore look different. For example, a lamp would look normal at 0 and look switched on at 1.

It is recommended to set all items to :0.

The separation of the items is done with a comma ','.

Prices are handled separately via the Economy System.
 Translated with www.DeepL.com/Translator (free version)