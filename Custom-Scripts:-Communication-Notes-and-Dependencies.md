# Custom Scripts: Communication Notes and Dependencies

The implementation and design of custom scripts in chiventure will depend on the implementations of WDL (how custom scripts are specified), Game State (how information about custom scripts are stored in the game struct), and Action Management (how custom scripts are run). Ensuring other teams are aware of these dependencies of custom scripts, over this past week, I have been communicating with the relevant teams, understanding what they have done and planned, and discussing our preliminary design for custom scripts and the potential dependencies that come along with it.

The following note documents dependencies and requirements from the custom scripts team that other teams can refer to.

## Action Management
### Meeting Notes
* Point of contact: Isaac Fink
* Meeting time: May 8th
* Action management does not plan to undergo a major restructuring like WDL++ is
* One of action management’s main responsibility is to execute an action from an action struct that they create themselves and an item struct:
   * This action struct is needed for two reasons
   1. Items can have multiple actions ⇒ Need to specify which action within the item to execute
   2. Actions have different types ⇒ Need to specify which do function to run
   * Since these two situations also apply to actions that are executed with custom scripts, it makes sense for action management to also create an action_type_t struct for custom script actions.
* Therefore, a new kind of action, on top of the current three (`item`, `path`, and `item-item`) should be created (e.g. `lua` --- see dependencies summary below)
* Also, a new do function would, thus, have to be created (e.g. `do_lua_action()` --- see dependencies summary below for more thorough requirement details)
   * We will handle the implementation ourselves, meaning we will not only execute the Lua script (which involves passing data on and off the stack), but also the overhead involved (opening the Lua state, libraries, etc.)
   * Since the Lua script will likely require information about the context of the game, most likely need to pass this function a `game_t` argument on top of the action and the item
   * This will also require a separate action function in CLI’s `operation.c/.h` file that calls this `do_lua_action()` function (e.g. `kindlua_action_operation()` --- see dependencies summary below)

### Dependencies Summary
* New action kind for Lua actions
```
enum action_kind {
    ITEM = 1, // ACTION <item> i.e. Action Type 1
    PATH = 2, // ACTION <path i.e. Action Type 2
    ITEM_ITEM = 3 // ACTION <item> <item> i.e. Action Type 3
    LUA = 4 // Action Type 4 (Lua)
};
```
* Ability to create `action_type_t` struct for custom script actions
   * E.g. `action_type_t lua_action = action_type_new(char * c_name, enum action_kind LUA)`
      * This should be possible already based on the current implementation of `action_type_new(...)` and `action_type_init(...)`
* A do function for custom script actions like `do_item_action(...)`, `do_path_action(...)`, `do_item_item_action(...)`
   * E.g. `do_lua_action(action_type_t *a, item_t *i, game_t *g, char **ret_string)`
      * `game_t` argument needed as the Lua script would likely have to do conditional checks on the current game state (such as accessing information about the inventory, rooms, etc.)
         * This is possible as `actionmanagement.h` includes `game-state/game.h`
* A parent function in `cli/src/operations.c` that calls `do_lua_action(...)` like `kind1_action_operation(...)`, `kind2_action_operation(...)`,  `kind3_action_operation(...)`
   * E.g. `kind4_action_operation(char *tokens[TOKEN_LIST_SIZE], chiventure_ctx_t *ctx)` that extracts the `game_t` from `ctx`, finds the desired action and item from `tokens`, and passes them into `do_lua_action(...)`
