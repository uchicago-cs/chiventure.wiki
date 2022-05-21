# Battles Demo Design Document
The goal of this demo is to highlight the different components of battles we have made this year. This includes run_turn_components, move_t, stat_t, battle_item_t, and battle_equipment_t. We will be adapting the old examples to showcase this demo. To do this, we will need to add new fields, add more example data structures and implement the run_turn_component.

## Using run_turn_component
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
This will showcase a move that is a stat changing move that effects both a user and an opponent
- name: "Life Drain"
- sp cost: 0
- accuracy: 100
- description: "Drains the enemy hp and adds it to the user"
- type: stat changing move
- stat_changes: decreases a targets hp, increases user's hp

#### piercing_jab
This will showcase a physical attacking move that does damage and changes the opponent's stats
- name: "Piercing Jab"
- sp cost: 0
- accuracy: 100
- description: "The user lunges towards the enemy, piercing their flesh, decreasing their defense"
- type: PHYS damaging move that changes opponent's stats
- stat_changes: decrease a targets phys_def

#### flame_charge
This will showcase a physical attacking move that does damage and changes the user's stats
- name: "Flame Charge"
- sp cost: 0
- accuracy: 100
- description: "The user surrounds themselves in flames and tackles the opponent, raising their speed"
- type: PHYS damaging move that changes user stats
- stat_changes: increase user speed

#### swords_dance
This will showcase a move that solely increases a user's stats
- name: "Swords Dance"
- sp cost: 0
- accuracy: 100
- description: "The user dances with swords, raising their attack"
- type: stat changing move
- stat_changes: increase user phys_atk

#### power_up_punch
This will showcase a physical attacking move that does damage and changes the user's phys_atk
- name: "Power Up Punch"
- sp cost: 0
- accuracy: 100
- description: "The user powers up their fist and punches the opponent, raising their physical attack"
- type: PHYS damaging move that changes user stats
- stat_changes: increase user attack

#### shadow_ball
This will showcase a magical attacking move that does damage and decrease the opponents mag_def
- name: "Shadow Ball"
- sp cost: 10
- accuracy: 100
- description: "The user gathers dark shadow energy into a ball and sends it to the opponent, decreasing their magical defense"
- type: MAG damaging move that changes opponent's stats
- stat_changes: decreases users mag_def

#### focus_blast
This will showcase a magical attacking move that does damage and has a lower accuracy rate
- name: "Focus Blast"
- sp cost: 10
- accuracy: 70
- description: "The user concentrates gathering their energy into a ball and fires it to the opponent"
- type: MAG damaging move
- stat_changes: none
