# Action Management/Game State - Item Stacking Design
***
## Introduction
Currently, an item has to have a unique item_id to be added to the following:
* A game
* A player's inventory
* A room
* An NPC's inventory

This wiki concerns itself with developing a design to allow multiple items with identical item_ids to be added to these containers.

Some notes:
* Items with the same item_id should NOT have to be otherwise identical; for example, there could be two items with item_id "apple," but one has the effect of increasing HP when eaten and one has the effect of poisoning the player when eaten
  * That being said, two completely identical objects should be allowed in the same container
* Contact the NPC team to inform them of any changes that may become necessary for their functions.
***
## Tentative Design
* Add a field to the `item_t` struct - a pointer to another item
  * This pointer points to an item with the same `item_id` as the current item
  * The head of the linked list is what is stored in the item hash table
* When adding an `item_t` to a game/room/inventory:
  * Check if the item already exists in the hashtable
  * If so, take the item from the hashtable and make the new item point to it
  * Store the new item in the hashtable slot
* When getting an `item_t` from a game/room/inventory:
  * Remove the item found immediately when hashing into, setting the hashtable to point to next
  * Additionally, set the removed item's next as NULL
  * Note that there is currently no function to remove an item from a game/room/player -> should probably write that
* When converting an item hashtable to an item linked-list:
  * Add item to list
  * Check if item's next != NULL
  * If so, iterate to next item and repeat
* When performing an action on an item: 
  * Try action on head of the list (passed as the item to `do_[blank]_action`)
  * If `possible_action`, `all_conditions_met`, and `do_all_effects all fail`, and item's next != NULL, try again with the next pointer
* Perhaps (most likely) refactoring by adding `add_item_to_hash` and `remove_item_from_hash` functions would be helpful (similar to `add_attribute_to_hash`)