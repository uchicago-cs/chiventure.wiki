## Structs in battle_structs.h
/* battle_items stub */
typedef struct battle_item {
    int id;
    bool is_weapon;
    int effectiveness_decrement;
    int quantity;
    int durability;
    char* name;
    char* description;
    bool battle;
    int attack;
    int defense;
    int hp;
    struct battle_item *next;
    struct battle_item *prev;
} battle_item_t;

/* moves stub */
typedef struct move {
    battle_item_t *item;
    int id;
    // NOTE: functions to create move_new do not take into account a name
    char* name;
    char* info;
    bool attack;
    int damage;
    int defense;
    struct move *next;
    struct move *prev;
} move_t;

/* stats stub */
typedef struct stat {
    int speed;
    int defense;
    int strength;
    int dexterity;
    int hp;
    int max_hp;
    int xp;
    int level;
} stat_t;

/* stat changes stub */
typedef struct stat_changes {
    int speed;
    int defense;
    int strength;
    int dexterity;
    int hp;
    int max_hp;
    int turns_left;
    struct stat_changes* next;
    struct stat_changes* prev;
} stat_changes_t;

## Structs in battle_common.h
/* AI move strategy options */
typedef enum difficulty
{
    BATTLE_AI_NONE = 0,
    BATTLE_AI_GREEDY = 1,
    BATTLE_AI_RANDOM = 2
} difficulty_t;

/* An environment enum that contains the following:
 * ENV_GRASS: grass
 * ENV_DESERT: desert
 * ENV_SNOW: snow
 * ENV_WATER: water
 * (temporary values, to be developed at a later time)
 */
typedef enum environment
{
    ENV_NONE = -1,
    ENV_GRASS = 0,
    ENV_DESERT = 1,
    ENV_SNOW = 2,
    ENV_WATER = 3
} environment_t;

/* A turn  enum that contains the following:
 * PLAYER: player turn
 * ENEMY: enemy/enemies turn
 */
typedef enum turn
{
    PLAYER = 0,
    ENEMY = 1
} turn_t;

/* gives the status of a battle */
typedef enum battle_status
{
    BATTLE_IN_PROGRESS,
    BATTLE_VICTOR_PLAYER,
    BATTLE_VICTOR_ENEMY,
    NO_BATTLE
} battle_status_t;

/* A combatant struct that contains the following:
 * name: combatant name
 * is_friendly: whether combatant is the player or enemy
 * class_type: class type
 * stats: pointer to stats module (stub)
 * moves: pointer to moves module (stub)
 * items: pointer to battle items module (stub)
 * ai: combatant's ai move strategy
 * next: allows for combatant lists using utlist.h
 * prev: allows for combatant lists using utlist.h
 */
typedef struct combatant
{
    char *name;
    bool is_friendly;
    class_t *class_type;
    stat_t *stats;
    move_t *moves;
    battle_item_t *items;
    difficulty_t ai;
    struct combatant *next;
    struct combatant *prev;
} combatant_t;

/* A battle struct that contains the following:
 * - player: a combatant pointer, storing the player
 * - enemy: a combatant pointer, storing the enemy/enemies
 * - environment: stores battle environment
 * - turn: a turn_t enum storing the current turn
 */
typedef struct battle
{
    combatant_t *player;
    combatant_t *enemy;
    environment_t environment;
    turn_t turn;
} battle_t;


## Structs in battle_flow_structs.h
/* Stub for the player struct in game-state */
typedef struct battle_player {
    // Other fields: hash handle, inventory, other stats
    char *player_id;
    class_t *class_type;
    stat_t *stats;
    move_t *moves;
    battle_item_t *items;
} battle_player_t;

/* Stub for the game_t struct in game-state */
typedef struct battle_game {
    // Would have other fields (eg hash tables for players, rooms, battle_items)
    battle_player_t *player;
    battle_t *battle;
} battle_game_t;

/* Stub, similar to chiventure_ctx_t except adding status, which
 * is an enum that gives the current status of the battle_game 
 * (see logic.h for details)
 */
typedef struct battle_ctx {
    // would have UI context here
    battle_game_t *game;
    // would have lookup table here
    battle_status_t status;
} battle_ctx_t;

battle_logic.h
[None]

battle_move_maker.h
[None]

battle_moves.h
[None]

battle_print.h
[None]

battle_state.h
[None]

battle_default_objects.h
[None]

battle_flow.h
[None]


