# Team Action Management - Teleportation Effect Design
***
## Introduction
While there is currently support for several different types of effects, one effect that is not yet supported is teleportation. The basic idea is that if an item with this effect is interacted with, then the player is transported to a location.
***
## Ideas
Note that currently, these are all extremely rough ideas subject to change. I'm basically using this page as a soundboard at which I throw whatever ideas I come up with. This will be cleaned up eventually.
* Relevant files:
  * `item.h`
    * `game_action_effect_t` -> Talk to Isaac about how he's overhauling it
      * Add action as a possible effect? Make teleportation into a new action? -> potentially be useful for future such as teleportation as a spell
  * `action_structs.h`
    * New action? Would be tempted to use `go`, but that requires checking a path while teleportation can throw a player wherever - 
    * Overhaul `do_path_action` to generalize movement? `do_move_action`? Helper functions go, teleport
  * `game_action.h`/`game_action.c`
    * `do_effect`/`do_all_effects` -> Looks like these functions just change the attribute to modify; again, knowing what the game_action_effect_t overhaul will look like will affect what I do with this
  * `actionmanagement.c`
    * If teleportation = only an effect - In theory, should not have to change anything here - do effect will handle what happens when teleportation occurs
    * If teleportation = new action - hoo boy
      * Overhaul `do_path_action` to generalize movement - would have to change parameters; how to specify teleportation?
      * "TELEPORT [room]" -> "TELEPORT [path]"? Just use to wrap around room so that function header does not change
        * 
      * Make sure to update get_actions.c so that cli registers stuff appropriately
  * `operations.c`
    * `kind2_action_operator` -> do different things if "GO" or if "TELEPORT" 
    * Or is that even necessary for now? After all, user should NOT be allowed to teleport normally, so if path find does not work then teleport via typing command "TELEPORT [path]" will fail -> leave that as a problem for someone else? Yeah I like that idea
  * `game.h`/`game.c`
    * `move_room` -> General enough that it can be used for teleportation with no changes; does not check for connections, just moves to room as long as the room exists.

Perhaps make teleportation available as an action, make action available as an effect BUT make non-effect teleportation illegal normally (and then custom actions can play with it as well?)

* Create helper function for WDL -> add teleportation as effect(item, item_action, room_to_teleport_to)
* Implement teleportation as an action, write tests for it
* Could be useful down the road if teleportation can be added as an effect, used as a spell, etc; but as of right now, teleportation would not be able to be utilized
* Therefore, is it even useful to implement this now?
* Clean this up and ask the team tomorrow
* 
***
## Tentative Design
Note that currently, these are all extremely rough ideas subject to change.
* Teleportation as a new action rather than just an effect
* game_action_effect_t can store an action?
***
## Implementation Details
In Progress
***
## Final Notes
In Progress