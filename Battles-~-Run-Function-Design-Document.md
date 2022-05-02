This function runs a battle from start to finish, calling battle setup functions under start_battle(). It accepts a linked list of turn_components (which is already decided by the developer) from the battle_cxt_t struct that is passed in, then runs a loop that executes the specified turn-phase order for each player in turn, calling battle_flow_move(), battle_flow_item(), and enemy_make_move() as well as a yet to be implemented function called apply_status_effects() to add support for status effects. The function checks for a winner at every step until one team wins. Then it cleans up the battle and returns to the world context. This design allows for more flexible battles, allowing the game designer to specify a turn structure that makes sense for their specific game.

Already Implemented Structs to include (may need some modification):

/* see battle_flow_structs.h */
typedef struct battle_player {
    // Other fields: hash handle, inventory, other stats
    char *player_id;
    class_t *class_type;
    stat_t *stats;
    move_t *moves;
    battle_item_t *items;
} battle_player_t;

/* see battle_flow_structs.h */
typedef struct battle_game {
    // Would have other fields (eg hash tables for players, rooms, battle_items)
    battle_player_t *player;
    battle_t *battle;
} battle_game_t;

/* see battle_common.h */
typedef enum battle_status
{
    BATTLE_IN_PROGRESS,
    BATTLE_VICTOR_PLAYER,
    BATTLE_VICTOR_ENEMY,
    NO_BATTLE
} battle_status_t;

Structs We Need to Implement:

/* Determined by the game creator, allows for players to either use an item or make a move in a turn or do both */
typedef struct turn_component {
  bool item;
  bool move;
  turn_component *next;
} turn_component_t;

/* A linked list of turn_components, used if a player can use multiple items in one turn or make multiple moves 
 * Will most likely be included in the battle_cxt_t
 */
typedef struct turn_component_list {
  bool item;
  bool move;
  turn_component *next;
} turn_component_list_t;

New Helper Functions:
/* Will apply the effect of the status of a player or NPC to their stats
*
* Parameters:
* 	-combatant: the current battle player before status effects
*
*Return:
*/	-returns a battle_player_t with status effects applied.
battle_player_t *apply_status_effects(battle_player_t *combatant);

/* Will apply the effect of the turn
*
* Parameters:
* 	-ctx: the current battle status
*
*Return:
*/	-returns the new battle status after the turn
battle_status_t *run_turn(battle_ctx_t *ctx);

Main Run Battle Funtion:
/* sets up, runs, and ends a rpg battle
 * runs each turn by carrying out the phases specified by a given linked list in battle context
 * 
 * parameters:
 * - battle_ctx_t *ctx; // the context struct that holds info about the battle
 * - npc_t *npc_enemy; // the enemy
 * - environment_t env; // the environment that the battle takes place in
 *
 * returns:
 * - the result of the battle.
 *
 */
battle_status_t *run_battle(battle_ctx_t *ctx, npc_t *npc_enemy, environment_t env);


