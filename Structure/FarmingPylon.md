# Farming Pylon

Image | Name | Made with | Internal Name
--- | --- | --- | ---
![](img/chebgonaz_farmingpylon_icon.png) | Farming Pylon | Hammer | `ChebGonaz_FarmingPylon`

**Requires**

- 15 Fine Wood
- 15 Iron Nails
- 1 Surtling Core

## Description

The Farming Pylon is a utility structure that harvests crops. It will pick crops so that you or a Neckro Gatherer can pick them up.

It doubles as an Armor Stand because it's supposed to be similar to a scarecrow.

## Crop IDs

Configurable via the `FarmingPylonPickableList` config entry.

By default, it attempts to harvest the following `Pickable`s (harvestable things you can press E on):

- `Pickable_Barley`
- `Pickable_Barley_Wild`
- `Pickable_Carrot`
- `Pickable_Dandelion`
- `Pickable_Flax`
- `Pickable_Flax_Wild`
- `Pickable_Mushroom`
- `Pickable_Mushroom_blue`
- `Pickable_Mushroom_JotunPuffs`
- `Pickable_Mushroom_Magecap`
- `Pickable_Mushroom_yellow`
- `Pickable_Onion`
- `Pickable_SeedCarrot`
- `Pickable_SeedOnion`
- `Pickable_SeedTurnip`
- `Pickable_Thistle`
- `Pickable_Turnip`

If you're crazy or curious, an (almost) complete list of all vanilla `Pickable`s is here and theoretically the pylon can pick all of them:

- `BlueberryBush`
- `RaspberryBush`
- `CloudberryBush`
- `Pickable_Barley`
- `Pickable_Barley_Wild`
- `Pickable_BlackCoreStand`
- `Pickable_BogIronOre`
- `Pickable_Branch`
- `Pickable_Carrot`
- `Pickable_Dandelion`
- `Pickable_DolmenTreasure`
- `Pickable_DragonEgg`
- `Pickable_DvergrThing`
- `Pickable_DvergrLantern`
- `Pickable_DvergrMineTreasure`
- `Pickable_DvergrStein`
- `Pickable_Fishingrod`
- `Pickable_Flax`
- `Pickable_Flax_Wild`
- `Pickable_Flint`
- `Pickable_ForestCryptRandom`
- `Pickable_ForestCryptRemains01`
- `Pickable_ForestCryptRemains02`
- `Pickable_ForestCryptRemains03`
- `Pickable_ForestCryptRemains04`
- `Pickable_Hairstrands01`
- `Pickable_Hairstrands02`
- `Pickable_MeatPile`
- `Pickable_Meteorite`
- `Pickable_MountainCaveCrystal`
- `Pickable_MountainCaveObsidian`
- `Pickable_MountainCaveRandom`
- `Pickable_MountainRemains01_buried`
- `Pickable_Mushroom`
- `Pickable_Mushroom_blue`
- `Pickable_Mushroom_JotunnPuffs`
- `Pickable_Mushroom_Magecap`
- `Pickable_Mushroom_yellow`
- `Pickable_Obsidian`
- `Pickable_Onion`
- `Pickable_RandomFood`
- `Pickable_RoyalJelly`
- `Pickable_SeedCarrot`
- `Pickable_SeedOnion`
- `Pickable_SeedTurnip`
- `Pickable_Stone`
- `Pickable_SunkenCryptRandom`
- `Pickable_SurtlingCoreStand`
- `Pickable_Tar`
- `Pickable_TarBig`
- `Pickable_Thistle`
- `Pickable_Tin`
- `Pickable_Turnip`

## Valharvest IDs

I am sometimes asked about how to get the farming pylon to work on [Valharvest](https://valheim.thunderstore.io/package/Frenvius/Valharvest/) stuff. If you do some digging, you can find the IDs for the Valharvest things tucked away inside the [plants.json](https://github.com/Frenvius/Valharvest/blob/master/JotunnModStub/Configs/plants.json) file:

- `apple_tree`
- `Pickable_Pepper`
- `Pickable_garlic_wild`
- `Pickable_Rice_wild`
- `Pickable_garlic`
- `Pickable_Rice`
- `Pickable_Tomato`
- `Pickable_Potato`
- `Pickable_Pumpkin`
- `sapling_pepper`
- `sapling_tomato`