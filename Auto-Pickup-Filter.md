# Auto Pickup Filter mod

This mod allows you to configure the automatic loot pickup feature of the game. There are three modes, which you can cycle through with the `L` key by default. When starting the game, this mod starts in the `Block trash` mode.

### Block all
This mode disables autolooting completely. No items will magically enter your inventory unless you pick it up manually.

### Block trash
This mode disables autolooting for a configured list of items. By default, this list is focused for the endgame, blocking things like leather, bones, greydwarf eyes, resin, basic wood, stone, and much more.

### Allow all
This mode is how the game works normally. If you walk over it and there's room and it's not too heavy, you'll pick it up.

## Configuration

Navigate to the `Valheim\BepInEx\Config` folder and open `com.loki.clientmods.valheim.autopickupfilter.cfg`. If it doesn't exist, run the game at least once with the mod installed for it to appear.

Edit the file with your favourite text editor to change the configuration of the following:
- LootKey: The key to press when you want to change the autoloot mode
- DefaultLootMode: The mode in which this mod will start
- BlockTrophies: Whether to also block all trophies when the mode is set to block trash. This is in addition to the custom blocklist; you can also block trophies individually.
- TrashList: This is a long line of text for each item that should be blocked. You can add or remove items from this line.
  - By default, the line is `$item_stone,$item_wood,$item_resin,$item_chain,$item_witheredbone,$item_bonefragments,$item_hardantler,$item_ancientseed,$item_leatherscraps,$item_deerhide,$item_trollhide,$item_greydwarfeye,$item_dandelion,$item_fircone,$item_pinecone,$item_beechseeds`
  - You can visit [the Localization page of the Valheim wiki](https://valheim.fandom.com/wiki/Localization) to see what the internal name is of each item. Make sure to prepend a `$` before each entry and separate each entry with a `,`