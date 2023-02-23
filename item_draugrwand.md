# Draugr Wand

Draugr are tough. They have a lot of HP and only fear nothing. They're even resistant to fire which will so easily destroy a skeleton. But they require flesh as well as bones to craft, as well as a decent level of Necromancy proficiency.

Image | Name | Made at | Internal Name
--- | --- | --- | ---
![](img/draugr_staff_icon.png) | Draugr Wand | Forge | `ChebGonaz_DraugrWand`

**Requires**

- 5 ElderBark
- 5 FineWood
- 5 Bronze
- 1 TrophyDraugr

## Creates

Image | Name | Consumes
--- | --- | ---
![](img/draugrwarrior.jpg) | [Draugr Warrior](minion_draugrwarrior.md) | 3 BoneFragments, 1 Meat
![](img/draugrarcher.jpg) | [Draugr Archer](minion_draugrwarrior.md) | 3 BoneFragments, 1 Meat

## Controls

Please see [Controls and States](wiki/Controls-and-States).

## Meat

It checks and consumes the first one it finds in the following order - so low quality meats are preferred to high quality:

- Boar Meat
- Neck Tail
- Deer Meat
- Lox Meat
- Wolf Meat
- Serpent Meat
- Chicken Meat
- Hare meat
- Seeker Meat

## Tiers

If you want to raise the draugr' damage via other mods, use the internal IDs listed below to raise the weapon damage.

Minion (Tier) | Necromancy Level (NL) | Base HP | Weapon (Internal ID) | Base Damage
--- | --- | --- | --- | ---
Warrior (1) | `>= 0`  | `100 + NL * modifier` | Draugr Axe (`draugr_axe`) | Slash 48, Chop 15
Archer (1) | `>= 0` | `100 + NL * modifier` | Draugr Bow (`draugr_bow`) | Pierce 48

## Quality

Quality improves minions overall, gives them stars, and increases their attack speed.

Necromancy Level (NL) | Quality
--- | ---
`>= 70` | 3 (two stars)
`>= 35` | 2 (one star)
`< 35` | 1 (no stars)

