# Battle Item Stats Changes

In battle_logic.c, there is `consume_battle_item()` function that applies battle stat changes (`apply_stat_changes()`) onto a combatant.

There are two contingencies that we believe ought to determine the stat changes that are being applied:
1. The player class (`class_t` type inside of `combatant_t` type)
2. The actually battle_item that we are consuming.

Here is a foundational tree of some of the battle_items, and the stat changes multipliers we think they should apply to different combatant class types:

## If Battle Item is **Sword**:
> If Player Class is **Warrior**:
> |  Health  |   Speed   |  Phys. Def  | Phys. Attack | Ranged Attack |  Magic Def  |  Magic Attack  |   Mana   | 
> |----------|-----------|-------------|--------------|---------------|-------------|----------------|----------|
> |   20     |    15     |     20      |      25      |       10      |     10      |      5         |    5     |
> 
> Else If Player Class is **Wizard**:
>