# Overview
Team: Alex Sheen, Celia Anderson, Isaaq Khader, Nathaniel Martinez, Sophie Veys

Below is the design document for RPG Battle Systems. Each of the four modules, the Battle Flow, Logic Handler, Battle State, and AI modules, are detailed below with a description of functions and structs.

In the future, we hope that.......................................................................
AI module more levels of difficulty
items are limited to battle_items not general items
 
## Battle Flow Module

### Relevant Files:
* `battle_flow.c`
* `battle_flow.h`
* `battle_flow_structs.c`
* `battle_flow_structs.h`

### Description:
The Battle Flow module depends on the rest of the modules to control what happens in the battle in runtime, based off REPL. The functions in Battle Flow provides the order of events in the battle and are at a higher level, so functions like eval_move_effects() make use of the more specific functions in the lower modules to carry out each step of the battle. 

**Structs:**
* 

**Functions:**
* start_game(): Starts the battle, calls battle until the battle is over. Makes new battle struct
* set_player(): sets up character struct
* set_enemy(): sets up enemy struct
* battle(): Calls other battle flow functions in the order that the battle will run in and uses logic handler functions to check if the game is over
* player_move(): Takes in the player’s action in runtime and uses logic handler to check if it’s valid, until we get a valid player move
* enemy_move(): Uses AI module to run the enemy player’s move
* eval_move_effects(): Given a valid move and a target, the effects of a move are applied 
* move_print(): Generates a message string that tells the player the results of a move 
* end_battle(): Finishes the battle, cleans up, generates message string 

## Battle State Module

### Relevant Files:
* `battle_state.c`
* `battle_state.h`
* `battle_structs.h`

### Description:
The Battle State Module stores all the information related to a battle. This includes things like the environment, the turn, and the combatants and their attributes. Any changes occurring in the battle will make their way here. 

**Structs:**

* `item_t`: A doubly-linked list containing all information for an item to be used in battle. 
  * `int id`: The ID number used to differentiate between items.
  * `int quantity`: The number of this item in a player's inventory.
  * `int durability`: The durability of the item (not implemented yet).
  * `char* description`: A short description of the item.
  * `bool battle`: ***************************************************************
  * `int attack`: The attack boost the item will give to combatant if used.
  * `int defense`: The defense boost the item will give to combatant if used.
  * `int hp`: The HP boost the item will give to combatant if used.
  * `struct item *next`: The next item in the inventory. NULL if last item.
  * `struct item *prev`: The previous item in the inventory. If first item, it points to HEAD.

* `move_t`: A doubly-linked list containing all information for a move that can be used in battle. 
  * `int id`: The ID number used to differentiate between moves.
  * `char* info`: A short description of the move.
  * `bool attack`: ***************************************************************
  * `int damage`: The power of the move, **_NOT_** the damage dealt.
  * `int defense`: The defense value of the move.
  * `struct item *next`: The next move in the list. NULL if last move.
  * `struct item *prev`: The previous move in the list. If first move, it points to HEAD.

* `stat_t`: A struct containing all information related to a combatant's attributes. 
  * `int speed`: The combatant's speed. Used to determine who goes first in battle.
  * `int defense`: The defense value of the player. Used in damage calculations.
  * `int dexterity`: The dexterity of the player. Not implemented yet.
  * `int hp`: The current HP of the combatant.
  * `int max_hp`: The max HP of the combatant.
  * `int xp`: The current XP of the combatant.
  * `int level`: The current level of the combatant.

* `combatant_t`: A doubly-linked list struct that contains all information about combatants in battle. 
  * `char* name`: The combatant's name.
  * `bool is_friendly`: Boolean differentiating between an enemy and a player.
  * `class_t *class`: The combatant's class. Refer to `playerclass/class_structs.h` for more information.
  * `stat_t *stats`: The stats of the combatant.
  * `move_t *moves`: The available moves to the combatant.
  * `item_t *items`: The combatant's inventory.
  * `struct combatant *next`: The next combatant; NULL if last combatant. Adds support for battles between more than 1 enemy or player, but this has not been implemented yet. 
  * `struct combatant *prev`: The previous combatant; if first move, points to HEAD.

* `enum turn_t`: An enum denoting whose turn it is in battle.
  * `PLAYER`: It is the player's turn.
  * `ENEMY`: It is the enemy's turn.

* `enum environment_t`: An enum denoting what environment the battle is taking place in. Effects surrounding this struct have not yet been implemented. 
  * `ENV_NONE`: There is no environment.
  * `ENV_DESERT`: It is a desert environment.
  * `ENV_SNOW`: It is a snowy environment.
  * `ENV_WATER`: It is an aquatic environment.

* `battle_t`: The struct containing all information about both combatants, environment, and the current turn. 
  * `combatant_t *player`: The friendly combatant. The user will play as the player.
  * `combatant_t *enemy`: The enemy combatant. An AI will control the enemy.
  * `environment_t`: The environment the battle is taking place in.
  * `turn_t`: The player whose turn it is.

**Functions:**
* `combatant_new()`: Allocates memory for and calls `combatant_init()` to initialize the `combatant_t` struct.
* `combatant_init()`: Initializes values in the `combatant_t` struct.
* `combatant_free()`: Frees the allocated memory for 1 combatant in a `combatant_t` struct.
* `combatant_free_all()`: Frees all combatants in the doubly-linked `combatant_t` struct.
* `battle_new()`: Allocates memory for and calls `battle_init()` to initialize the `battle_t` struct.
* `battle_init()`: Initializes values in the `battle_t` struct.
* `battle_free()`: Frees allocated memory for a `battle_t` struct

## Logic Handler Module

### Relevant Files:
* `battle_logic.c`
* `battle_logic.h`

### Description:
The Logic Handler module reads and updates the battle state during battle by managing those functions accordingly. Some functions help keep the battle flow in place by checking if the battle is over or determining what player gets the first move, while other functions use battle logic to manipulate the battle state directly (ex: using an item and applying the item's effects to the stats_t struct). 

**Structs:**
* `enum battle_status_t`: Specifies the current state of battle; return value of `battle_over()`.
  * `BATTLE_IN_PROGRESS`: The battle is currently ongoing.
  * `BATTLE_VICTOR_PLAYER`: The battle has been won by the player.
  * `BATTLE_VICTOR_ENEMY`: The battle has been won by the enemy.

**Functions:** 
* `check_target()`: Checks the targets of a move to see if they exist and are targetable
* `battle_over()`: Checks if battle is over; returns a `battle_status_t` struct. 
* `goes_first()`: Determines what player goes first; combatant with the higher speed stat goes first. 
* `find_item()`: Finds the desired item in the given combatant's inventory.
* `consume_item()`: Applies the effects of the item to the combatant's stat struct.
* `use_item()`: Calls `consume_item()` and decrements the quantity of the item by 1. 
* `award_xp()`: Awards XP to a player by increasing the XP stat. 

## AI Module

### Relevant Files:
* `battle_ai.c`
* `battle_ai.h`

### Description:
The AI module deals with functions specific to only the AI player. General functions that deal with move effects and applying damage that can apply to both the player and the enemy AI are in the Logic Handler. The AI module focuses on determining the AI’s moves systematically or randomly, depending on the difficulty level of the game. 

**Structs:**
* `enum difficulty_t`: Used as an input in `give_move()`, `enum difficulty` specifies the type of move to be returned.
  * `BATTLE_AI_GREEDY`: Return the move that will deal the most damage.
  * `BATTLE_AI_RANDOM`: Return a random move. 


**Functions:** 
* `give_move()`: This is the main function of the AI Module. `give_move()` will call the appropriate functions (below) to return a move consistent with the specifications of the difficulty enum input. This function will be called during battle to simulate an AI.
* `find_random()`: Returns a random enemy move; called by `give_move()`.
* `find_greedy()`: Returns the move that will deal the most damage to the player; called by `give_move()`.
* `damage()`: Calculates the damage to be dealt by enemy to player but does **_NOT_** apply damage; used by `find_greedy()` to find the greediest move. 

***

(5/8/20 Meeting)

* Battle Flow Module - controls overarching logic of the battle, does player/enemy turns
  * Battle State- tracks the things in the battle, provides a bunch structs to hold battle info
    * Holds new/init/free, other convenience functions
    * Battle Struct
      * Array of pointers to player characters
      * Array of pointers to enemy characters 
      * Character Struct- has data and function pointers
        * Status - enum
        * Items inventory array
        * Stats Struct- [stub currently]
        * Moves - Array of pointers to learned Moves
        * Moves Struct, database stored in location to be determined in the future
          * Metadata
            * Name
            * Description for hit/miss
            * Type/Class
          * Attack Info
             * Damage of move
             * Heal of move
             * Target- self vs enemy
             * Accuracy
          * Status Effect - enum
          * Chance of afflicting status
       * Environment Struct / Enum?
       * Turn - enum
  * Logic Handler- makes sure that everything’s updating ok, Reads and updates battle state during the battle
      * check_target()- Checks the targets of a move to see if they exist and are targetable
      * check_effectiveness() - Checks the move's effectiveness against a certain target
      * mod_STAT() - Modifies a certain STAT value (hp, defense)
      * battle_over() - checks if battle is over
      * Applying status effects
      * Receives action from player, checks if valid (can’t open a door during battle)
  * AI
      * Get_enemy_move- Hardcoding to use first move or a random move
      * Calculates player/enemy health, figures out most effective

* Summary: 
   * Battle flow- provides the runtime, controls what happens
   * AI- makes informed/automated decisions, action- makes informed/automated decisions
   * Logic handler- makes sure we use data responsibly
   * Battle State- holds data

* Example (to help with description of battle flow): 

While true:
  - Read
     - player types “attack goblin”
  - Eval
     - Deal damage from player
     - Determine enemy action
     - Deal enemy damage to player
  - Print
     - Print “you attacked the goblin for 123 damage”
     - Print “goblin attacked you for 12 damage” or “the goblin died”
