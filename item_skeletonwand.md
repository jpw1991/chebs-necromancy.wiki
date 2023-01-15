# Skeleton Wand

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
![](img/poisonskeleton.jpg) | Poison Skeleton | 3 BoneFragments  | No

## Armor

Holding Shift while summoning a skeleton permits it to wear armor or become a mage. Armor dramatically increases the toughness of a skeleton.

Armor| Defence | Consumes
--- | --- | ---
Leather | 6 | 5 LeatherScraps OR 5 DeerHide
Bronze | 24 | 1 Bronze
Iron | 46 | 1 Iron
Black Metal | 84 | 1 Black Metal

### Trivia

- Armor worn by skeletons is the same as worn by players, except for the helmet. Skeleton heads are bigger, so a custom helmet that's slightly larger is worn by them.
- Black Metal armor is just iron armor with 2x the defence and darkened.
- Black Metal armor can be worn by the player.

## Tiers

Minion (Tier) | Necromancy Level (NL) | Base HP | Weapon | Base Damage
--- | --- | --- | --- | ---
Warrior (3)  | `>= 60` | `20 + NL * modifier` | Custom Draugr Axe | Slash 75, Chop 15
Warrior (2) | `>= 30` | `20 + NL * modifier` | Skeleton Sword | Slash 50
Warrior (1) | `< 30`  | `20 + NL * modifier` | Club | Slash 12
Archer (3) | `>= 75` | `20 + NL * modifier` | Brown Bow | Pierce 40
Archer (2) | `< 35`  | `20 + NL * modifier` | Blue Bow | Pierce 20
Archer (1) | `< 30`  | `20 + NL * modifier` | Green Bow | Pierce 10
Mage (3) | `< 75`  | `20 + NL * modifier` | Fireball III | Blunt 30, Fire 120
Mage (2) | `< 35`  | `20 + NL * modifier` | Fireball II | Blunt 20, Fire 80
Mage (1) | `< 30`  | `20 + NL * modifier` | Fireball I | Blunt 10, Fire 40
Poison (1) | `>= 50` | `100 + NL * modifier` | Poison Mace | Blunt 20, Poison 30

## Quality

Quality improves skeletons overall, gives them stars, and increases their attack speed.

Necromancy Level (NL) | Quality
--- | ---
`>= 70` | 3 (two stars)
`>= 35` | 2 (one star)
`< 35` | 1 (no stars)
