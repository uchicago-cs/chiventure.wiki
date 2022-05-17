Quests are currently formatted where each player can have multiple quests, and each quest has a task tree associated with it. We would like to allow the player to have command-line options which would show the quests the player currently has and the specific tasks in each quest. This would require two functions: `view_all_quests` and `display_tasks`. Ideally when the player types into the command line "view all quests", all of the quests that the player currently has will be printed on the screen. Quests utilize a `quest_id` which is a string description of the quest, so the `quest_id` is what would be printed. The player can then choose to view one specific quest, possibly by typing in "display quest "Acquire Trident"" which would then call a function written by the GUI team that displays the task tree associated with that particular quest. The player struct is formatted as below:
```C
/* A reference to a given quest from game_state that the player has unlocked 
 * 
 * Completion functions as follows:
 *   -1: failed quest
 *    0: quest has not been started
 *    1: quest has been started but not completed
 *    2: quest has been completed
*/
typedef struct player_quest {
    char *quest_id;
    int completion;
    UT_hash_handle hh;
} player_quest_t;
typedef struct player_quest player_quest_hash_t;

/* A player in game */
typedef struct player {
    /* hh is used for hashtable, as provided in uthash.h*/
    UT_hash_handle hh;

    /* Unique id identifying the player */
    char *player_id;

    /* The player's current level */
    int level;

    /* The cumulative total of experience points acquired by the player */
    int xp;

    /* A string containing the player's race */
    char *player_race;

    /* The player's current class. class_t contains the base stats, and skills for that class at
    the beginning of a game. These may change throughout the game, so their current states are stored 
    in the health, player_stats, player_skills fields in this player struct */
    class_t *player_class;

    /* All of the stats, with their values, the player has. This should include
    both the maximum and current health if health is a feature of the current game */
    stats_hash_t *player_stats;

    /* The current skills known to the player */
    skill_inventory_t *player_skills;

    /* All of the effects the player is currently experiencing */
    effects_hash_t *player_effects;

    /* The current items held by the player*/
    item_hash_t *inventory;

    /* The current quests associated with the player */
    player_quest_hash_t* player_quests;

    /* The current tasks associated with the player */
    player_task_hash_t* player_tasks;

    /* The current moves available to the player */
    move_t *moves;
} player_t;
```
We also have the function `get_player_quest_from_hash` which we can use to get every single quest that the player has at any given point.
```C
/* Refer to quests_state.h */
player_quest_t *get_player_quest_from_hash(char *quest_id, player_quest_hash_t *hash_table)
{
    player_quest_t *q;
    HASH_FIND_STR(hash_table, quest_id, q);
    return q;
}
```
### CLI Functions
From CLI, we would most likely need two functions. `view_all_quests` could take in a `player_t` then iterate through the entire `player_quest_hash_t` to print out all quests. `display_quest` could take in a `quest_id` then display the tasks.