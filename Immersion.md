This is a collection of minimods that aim to create a more immersive experience. It currently features 3 minimods:

- Toggle (Mini)map
- Disable healthbars
- Build (some) buildings without having a workbench nearby

## Map mod
Use this mod to disable the map and minimap. Keep the map disabled for a challenging experience, especially when you have to hunt bosses and other biomes while still being able to find your way home using nothing but the sun and manually placed signposts. By default, press `ctrl+o` to toggle it.

## Build without workbench mod
With this mod you can configure which building pieces won't need a crafting station (e.g. workbench for wooden structures). By default it is configured to allow you to always be able to place wooden poles, signs and a wooden torch.

## Disable health bars
This mod removes all health bars and addition details that show up above enemies. It also removes the boss bar.

# Configuration
Navigate to `Valheim\BepInEx\config` to edit each immersion mod's config called `com.loki.clientmods.valheim.immersion.<mod>.cfg` in the text editor of your choice. If these files don't exist, please run the game at least once with the mod enabled and check again.

## Minimap
- StartsEnabled - set this to true to start with this mod enabled, so the map is disabled.
- Hotkey - this is the hotkey to press to toggle the map in-game.

## No health bars
- Enabled - set this to true to enable the mod, which removes the health bars

## Build without workbench
- Enabled - set this to true to enable the mod, which allows you to build (some) pieces without their required crafting station
- PiecesAllowedWithoutCraftingStation - The pieces that don't need a crafting station. By default, it is set to `$piece_logbeam2,$piece_logbeam4,$piece_logpole2,$piece_logpole4,$piece_woodbeam1,$piece_woodbeam2,$piece_woodbeam26,$piece_woodbeam45,$piece_woodpole,$piece_woodpole2,$piece_groundtorchwood,$piece_sign`
- IgnoreCraftingStations - a list of crafting stations that will _never_ be required. Use this if you don't want to need a workbench nearby in order to build anything.

See [the Localization page of the Valheim wiki](https://valheim.fandom.com/wiki/Localization) to see what each piece or crafting station is named. Make sure to prefix entries with `$` and separate them with `,`