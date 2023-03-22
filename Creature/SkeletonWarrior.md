# Skeleton Warrior

![](img/warriorskeleton.jpg)

Skeleton Warriors are melee units and their weapons are dependent upon what's in your inventory when you create them. Use B while wielding a Skeleton Wand to create a warrior, or Shift+B to create an armored one.

## Types

Type | Defence | Base Damage | Requirements | Description
--- | --- | --- | --- | ---
Naked | 0 | 12 | Nothing | Club warrior.
Leather | 6 | 12 | Deer Hide/Leather Scraps | Club warrior in leather armor.
Troll Leather | 18 | 12 | Troll Hide | Club warrior in leather armor.
Wolf Leather | 18 | 12 | Wolf Pelt | Club warrior in leather armor.
Lox Leather | 18 | 12 | Lox Pelt | Club warrior in leather armor.
Bronze | 24 | 35 | Bronze | Axe/Sword/Mace warrior with bronze equipment.
Iron | 46 | 55 | Iron | Axe/Sword/Mace warrior with iron equipment.
Black Metal | 75 | 84 | Black Metal | Axe/Sword/Mace warrior with black metal equipment. 
Porcupine | Varies | 80 | 5 Needles | Porcupine warrior. Can wear any armor, but wields a Needle Mace.

## Internal IDs

If you want to know the internal IDs of the creatures and the equipment that they use, here's the info.

Type | Internal ID | Equipment IDs
--- | --- | ---
Naked | `ChebGonaz_SkeletonWarrior` | `ChebGonaz_SkeletonClub`
Leather | `ChebGonaz_SkeletonWarrior` | `ChebGonaz_SkeletonClub`, `ChebGonaz_SkeletonHelmetLeather`, `ArmorLeatherChest`, `ArmorLeatherLegs`
Bronze |`ChebGonaz_SkeletonWarriorTier2` | `ChebGonaz_SkeletonMaceBronze`, `ChebGonaz_SkeletonSwordBronze`, `ChebGonaz_SkeletonAxeBronze`, `ChebGonaz_SkeletonHelmetBronze`, `ArmorBronzeChest`, `ArmorBronzeLegs`
Iron | `ChebGonaz_SkeletonWarriorTier3` | `ChebGonaz_SkeletonMaceIron`, `ChebGonaz_SkeletonSwordIron`, `ChebGonaz_SkeletonAxe`, `ChebGonaz_SkeletonHelmetIron`, `ArmorIronChest`, `ArmorIronLegs`
Black Metal | `ChebGonaz_SkeletonWarriorTier4` | `ChebGonaz_SkeletonMaceBlackMetal`, `ChebGonaz_SkeletonSwordBlackMetal`, `ChebGonaz_SkeletonAxeBlackMetal`, `ChebGonaz_SkeletonHelmetBlackIronSkeleton`, `ChebGonaz_ArmorBlackIronChest`, `ChebGonaz_ArmorBlackIronLegs`
Porcupine | `ChebGonaz_SkeletonWarriorNeedle` | `ChebGonaz_SkeletonMaceNeedle`
