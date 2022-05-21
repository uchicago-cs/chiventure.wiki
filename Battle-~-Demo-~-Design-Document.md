# Battles Demo Design Document
The goal of this demo is to highlight the different components of battles we have made this year. This includes run_turn_components, move_t, stat_t, battle_item_t, and battle_equipment_t.


As we would like to showcase our run_turn_component and the flexibility it offers the game designer, we would like to set the turn component list to have 2 turn components. For the first turn component, a user can choose between using an item or a move. For the second turn component, a user can choose between using a move or pass for that turn component. This way, we will be able to show how a game designer can make a turn as many actions as they want.


## Different examples for items, moves, and equipment
### battle_item_t examples
#### smoke_bomb
This will showcase a debuffing "attacking" item
- name: "Smoke Bomb"
- description: "Prevents the enemy from seeing, decreasing their defense and accuracy"
- stat_changes: decreases a targets phys_def, mag_def, and accuracy

#### berserk_potion 
This will showcase an item that buffs a user while also debuffing them
- name: "Berserk Potion"
- description: "Makes the user go berserk, losing all sanity. Increases all attack stats but decreases all defense stats"
- stat_changes: increases a users phys_atk, mag_atk, and crit. decreases a users phys_def, mag_def.
#### sp_restore 
This will showcase an item that effects SP cost
- name: "SP Restore"
- description: "Restores the user's SP."
- stat_changes: restores a user's sp by 20.

### battle_move_t examples
#### life_drain
- name: "Life Drain"
- description: "Drains the enemy hp and adds it to the user"
- stat_changes: decreases a targets hp, increases user's hp

#### piercing_jab
- name: "Piercing Jab"
- description: "Drains the enemy hp and adds it to the user"
- stat_changes: decreases a targets hp, increases user's hp
