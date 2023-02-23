# Skeleton Wand

Skeletons are versatile and require only bones to make. They are resistant to piercing damage but have lower HP than Draugr do and are weak to blunt damage.

Image | Name | Made at | Internal Name
--- | --- | --- | ---
![](img/skeleton_staff_icon.png) | Skeleton Wand | Workbench | `ChebGonaz_SkeletonWand`

## Requires

- 5 Wood
- 1 Stone

## Creates

Image | Name | Consumes | Can Wear Armor?
--- | --- | --- | ---
![](img/warriorskeleton.jpg) | Skeleton Warrior | 3 BoneFragments | Yes
![](img/skelearcher.jpg) | Skeleton Archer | 3 BoneFragments  | Yes
![](img/mageskele.jpg) | Skeleton Mage | 3 BoneFragments, 1 SurtlingCore  | Yes
![](img/poisonskeleton.jpg) | Poison Skeleton | 3 BoneFragments, 1 Guck  | Yes
![](img/skeletonwoodcutter.jpg) | Skeleton Woodcutter | 3 BoneFragments, 1 Flint | No
![](img/skeletonminer.jpg) | Skeleton Miner | 3 BoneFragments, 1 HardAntler | No

## Controls

All controls are configurable via config. By default:

Key(s) | Effect | Description
--- | --- | ---
`B` | Create minion. | Creates a minion. Holding `Shift` will unlock resource consumption.
`H` | Create archer minion. | Holding `Shift` will unlock resource consumption.
`F` | **Follow** | Nearby minions will follow (configurable range).
`T` | **Wait** | Following minions will wait.
`Shift+T` | **Roam** | Following minions will roam.
`G` | Following minions teleport to you

## Armor

Holding Shift while summoning a skeleton permits it to wear armor or become a mage. Armor dramatically increases the toughness of a skeleton.

Armor| Defence | Consumes | Internal IDs
--- | --- | --- | ---
Leather | 6 | 5 LeatherScraps OR 5 DeerHide | `ChebGonaz_SkeletonHelmetLeather`, `ArmorLeatherChest`, `ArmorLeatherLegs`
Bronze | 24 | 1 Bronze | `ChebGonaz_SkeletonHelmetBronze`, `ArmorBronzeChest`, `ArmorBronzeLegs`
Iron | 46 | 1 Iron | `ChebGonaz_SkeletonHelmetIron`, `ArmorIronhest`, `ArmorIronLegs`
Black Metal | 84 | 1 Black Metal | `ChebGonaz_SkeletonHelmetBlackIronSkeleton`, `ChebGonaz_ArmorBlackIronChest`, `ChebGonaz_ArmorBlackIronLegs`

Mages always wear the `ChebGonaz_SkeletonMageCirclet` if armored; otherwise nothing.

### Trivia

- Armor worn by skeletons is the same as worn by players, except for the helmet. Skeleton heads are bigger, so a custom helmet that's slightly larger is worn by them. The custom helmets internal IDs are:

- Black Metal armor is just iron armor with 2x the defence and darkened.
- Black Metal armor can be worn by the player.

## Tiers

If you want to raise the skeletons' damage via other mods, use the internal IDs listed below to raise the weapon damage.

Minion (Tier) | Necromancy Level (NL) | Base HP | Weapon (Internal Name) | Base Damage
--- | --- | --- | --- | ---
Warrior (3)  | `>= 60` | `20 + NL * modifier` | Custom Draugr Axe (`ChebGonaz_SkeletonAxe`) | Slash 75, Chop 15
Warrior (2) | `>= 30` | `20 + NL * modifier` | Skeleton Sword (`skeleton_sword2`) | Slash 50
Warrior (1) | `< 30`  | `20 + NL * modifier` | Club (`ChebGonaz_SkeletonClub`) | Slash 12
Archer (3) | `>= 75` | `20 + NL * modifier` | Brown Bow (`skeleton_bow2`) | Pierce 40
Archer (2) | `< 35`  | `20 + NL * modifier` | Blue Bow (`ChebGonaz_SkeletonBow2`) | Pierce 20
Archer (1) | `< 30`  | `20 + NL * modifier` | Green Bow (`ChebGonaz_SkeletonBow`) | Pierce 10
Mage (3) | `< 75`  | `20 + NL * modifier` | Fireball III (`ChebGonaz_SkeletonFireballLevel3`) | Blunt 30, Fire 120
Mage (2) | `< 35`  | `20 + NL * modifier` | Fireball II (`ChebGonaz_SkeletonFireballLevel2`) | Blunt 20, Fire 80
Mage (1) | `< 30`  | `20 + NL * modifier` | Fireball I (`ChebGonaz_SkeletonFireballLevel1`) | Blunt 10, Fire 40
Poison (3) | `>= 85` | `100 + NL * modifier` | Poison Mace (`ChebGonaz_SkeletonMace3`) | Blunt 80, Poison 50
Poison (2) | `>= 65` | `100 + NL * modifier` | Poison Mace (`ChebGonaz_SkeletonMace2`) | Blunt 40, Poison 40
Poison (1) | `>= 50` | `100 + NL * modifier` | Poison Mace (`ChebGonaz_SkeletonMace`) | Blunt 20, Poison 30

## Quality

Quality improves skeletons overall, gives them stars, and increases their attack speed.

Necromancy Level (NL) | Quality
--- | ---
`>= 70` | 3 (two stars)
`>= 35` | 2 (one star)
`< 35` | 1 (no stars)
