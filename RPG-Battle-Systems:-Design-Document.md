Team: Alex Sheen, Celia Anderson, Isaaq Khader, Nathaniel Martinez, Sophie Veys

Below is the design document for RPG Battle Systems. Each of the four modules, the Battle Flow, Logic Handler, Battle State, and AI modules, are detailed below with a description and possible functions and structs. The bottom of this document has notes from the 5/8/20 meeting. 

Stubs that might be required while working with initial implementations of the battle systems design would be simulating stats (so that Battle State and Logic Handler can work with reading and modifying stats), player class (to test moves that work with different classes), and how we would take in certain actions that use moves. 
 
## Battle Flow Module

The Battle Flow module depends on the rest of the modules to control what happens in the battle in runtime, based off REPL. The functions in Battle Flow provides the order of events in the battle and are at a higher level, so functions like eval_move_effects() make use of the more specific functions in the lower modules to carry out each step of the battle. 

Functions:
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

The Battle State Module stores all the information related to a battle. This includes things like the environment, the turn, and the characters and their attributes. Any changes occurring in the battle will eventually make their way here. 

Functions:
* is_alive() - returns true if health stat is above 0
* get_status() - returns current status
* set_status() - sets current status
* has_item() - checks if player has a certain item
* use_item() - removes item from inventory
* get_STAT() - returns character's stat
* set_STAT() - sets character's stat
* has_move() - checks if player has a certain move
* get_moves() - returns Moves array

Structs:
* Battle struct (Stores information about the current battle)
  * Array of pointers to player character structs
  * Array of pointers to enemy character structs
  * Environment (struct / enum?)
  * Turn (enum)
* Character struct (Stores information about a character, which could be the player or the enemy; could have data and function pointers)
  * Status - enum (or struct?)
  * Items inventory array
  * Stats Struct- [stub currently]
  * Moves - Array of pointers to learned Move structs
* Move struct, database stored in location to be determined in the future
   * Metadata (could be its own struct or just a category of these fields)
      * Name (char*)
      * Description for hit/miss (char*)
      * Type/Class
   * Attack Info (could be its own struct or just a category of these fields)
      * Damage of move (maybe some array based off how stats is implemented?)
      * Heal of move (maybe some array based off how stats is implemented?)
      * Target- self vs enemy 
      * Accuracy (int)
   * Status Effect - enum
   * Chance of afflicting status (could be an int representing % chance)

## Logic Handler Module

The Logic Handler module reads and updates the battle state during the battle. It checks that functions manipulating actions, battle effects, etc are being called and used properly and then manipulates the battle state, such as going to the next turn or according to the logic of the battle. It also checks when the battle ends. 

Functions: 
* valid_action(): Given action from a player, checks if that action is valid (e.g. can’t open door during battle)
* check_target(): Checks the targets of a move to see if they exist and are targetable
* check_effectiveness(): Checks the move's effectiveness against a certain target
* mod_STAT(): Modifies a certain STAT value (hp, defense)
* mod_status_effects(): Applies status effects to a character
* set_turn(): Sets the turn to the next character
* battle_over(): checks if battle is over

## AI Module

The AI module deals with functions specific to only the AI player. More general functions to deal with move effects and targets that can apply to both the player and the enemy AI are in the Logic Handler. The AI module focuses on determining the AI’s moves either systematically or randomly, as this requirement is unique to the AI. AI difficulty is not yet included here, as it is not necessary to implement right away, but this module can be adapted for it. 

Functions: 
* get_enemy_move(): Hardcoding to use first move or a random move, or possibly most effective move. Depending on how exactly we want to implement this, we can have the following functions for different implementations and hide the exact implementation within this function. Later, if we add in AI difficulty, we could possibly have an enemy struct point to different move functions that correspond to a particular difficulty. 
* random_move(): Gets random move for the enemy
* first_move(): Hardcoding to use first move for the enemy
* effective_enemy_move(): Calculates most effective move for the AI, for get_enemy_move. 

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
