# Battle Item Stats Changes

In battle_logic.c, there is `consume_battle_item()` function that applies battle stat changes (`apply_stat_changes()`) onto a combatant.

There are two contingencies that we believe ought to determine the stat changes that are being applied:
1. The player class (`class_t` type inside of `combatant_t` type)
2. The actually battle_item that we are consuming.

## These are the stats that can be changed:

    `int speed;     //the amount speed changes from a stat change
    int max_sp;     //the amount max_sp changes from a stat change
    int sp;         //the amount sp changes from a stat change
    int phys_atk;   //the amount phys_atk changes from a stat change
    int mag_atk;    //the amount mag_atk changes from a stat change
    int phys_def;   //the amount phys_def changes from a stat change
    int mag_def;    //the amount mag_def changes from a stat change
    int crit;       //the amount crit changes from a stat change
    int accuracy;   //the amount accuracy changes from a stat change
    int hp;         //the amount hp changes from a stat change
    int max_hp;     //the amount max_hp changes from a stat change`

Here is a foundational tree of some of the battle_items, and the stat changes multipliers we think they should apply to different combatant class types:

## If Battle Item is **Strength Up**:
> If Player Class is **Warrior**:
> |  speed   |   max_sp  |  sp  | phys_atk | mag_ark |  phys_def  |  mag_def  |   crit   |  accuracy | hp | max_hp | turns_left|
> |----------|-----------|------|----------|---------|------------|-----------|----------|-----------|----|--------|-----------|
> |   20     |    15     |  20  |    25    |   10    |     10     |    5      |    5     |     10    | 1  |   10   |     3     |  
>  
> Else If Player Class is **Wizard**:
> |  speed   |   max_sp  |  sp  | phys_atk | mag_ark |  phys_def  |  mag_def  |   crit   |  accuracy | hp | max_hp | turns_left|
> |----------|-----------|------|----------|---------|------------|-----------|----------|-----------|----|--------|-----------|
> |   20     |    15     |  20  |    25    |   10    |     10     |    5      |    5     |     10    | 1  |   10   |     3     | 

## If Battle Item is **Sword**: