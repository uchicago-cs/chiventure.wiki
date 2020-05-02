# Team Action Management - End Conditions Design (Eric Chang)
***
## Introduction
As of writing this, the only way to end a game is if a player moves into a "final room." This document describes the design of an additional game-ending mechanism: the game ends if specific items have been interacted with such that their attributes have been changed to an "end state." After the implementation of this feature, a game can end in three different ways:
1. A player moves into a "final room"
2. Specific items have been interacted with appropriately
3. A combination of the above two methods
***
## Basic Idea
### How will this new mechanism be implemented?
* The file `include/game-state/item.h` includes definitions for a `game_action_condition_t` struct, which would appropriately store an end condition. This struct contains:
  * a pointer to an item
  * a pointer to an attribute to check
  * the expected value of the attribute
* `include/game-state/item.h` also contains a definition for an `action_condition_list_t`, which would appropriately store a list of end conditions.
* This list will be stored in the `game_t` struct defined in `include/game-state/game.h` as the field `action_condition_list_t *end_conditions`.

### How can end conditions be added to a game?
The following function (which would add an end condition to a game's list of end conditions) will be added to game state's item module:

`int add_end_condition_to_game(game_t *game, game_action_condition_t *end_condition)`

Parameters:
* `game` - the game to which `end_condition` should be added to
* `end_condition` - the new end condition for this game

Returns:
* `FAILURE` if the end condition cannot be added to the game. This can occur if:
  * the item in `end_condition` is not already part of the game
  * the attribute to check does not exist or is not an attribute of the item
* `SUCCESS` if the end_condition is successfully added to the game.

A note to WDL: since `add_end_condition_to_game` requires the item referenced in `end_condition` to already be a part of game, end conditions should not be added to a game until after items have been added.
### How will end conditions be checked during a game?
* The following function (which would check if all end conditions have been met) would be added to game state's item module:

`bool end_conditions_met(game_t *game)`

Parameters:
* `game` - the game to check the end conditions of

Returns:
* `true` if:
   * all end conditions have attributes with their expected values
   * no end conditions exist (end_conditions is NULL)
* `false` if the attribute of at least one end condition does not match with its expected value
### How will end conditions be removed from a game?
In progress
***
## Summary of Additions to the Interface
In progress
***
## Implementation Details
In progress
***
## Final Notes
In progress