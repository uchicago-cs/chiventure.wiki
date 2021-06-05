As of spring 2021, quest functionality has significantly changed since the design outlined in [the original design document](https://github.com/uchicago-cs/chiventure/wiki/Quests-~-Design-Document).

## Quest Features
### Structure of a quest
Quests are currently implemented as a doubly-linked non-binary tree of achievements. Achievements presently must be completed **in order** going from the root to any leaf of the tree to complete a quest. Below are the structs that presently make up a quest:
```C

typedef struct passive_mission{
    int xp;
    int levels;
    int health;
} passive_mission_t;

typedef struct active_mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
    npc_t *npc_to_kill;
    room_t *room_to_visit;
} active_mission_t;

typedef union mission {
    active_mission_t *a_mission;
    passive_mission_t *p_mission;
} mission_t;

typedef struct achievement {
    mission_t *mission;
    char *id;
    bool completed;     //0 is not completed, 1 is completed
} achievement_t;

typedef struct achievement_tree {
    achievement_t *achievement;
    struct achievement_tree *parent;     //parent node of achievement
    struct achievement_tree *rsibling;     //the nearest right-hand sibling of the achievement node
    struct achievement_tree *lmostchild;     //the leftmost child of the achievement node
} achievement_tree_t;

typedef struct reward {
   int xp;
   item_t *item;
} reward_t;

typedef struct stat_req {
    int hp;
    int level;
} stat_req_t;

typedef struct quest  {
    UT_hash_handle hh;
    long int quest_id;
    achievement_tree_t *achievement_tree;
    reward_t *reward;
    stat_req_t *stat_req;
    int status;  
} quest_t;

typedef struct quest quest_hash_t;
```
These eight structs are the basis of quest functionality. The last one makes a quest hashable so that each quest can be referenced by a `quest_id`.

In addition to new, init, and free functions for each struct, we also provide the following functionality:
```C
/* 
 * Determines whether a player can start a quest with their base stats
 * 
 * Parameter:
 * - quest: a quest
 * - player: a player
 * 
 * Returns:
 * - 1: a player can start the quest
 * - 0: a player cannot start the quest
 */
int can_start_quest(quest_t *quest, player_t *player);

/* Adds an achievement to the tree given an parent tree id
 *
 * Parameters:
 * - quest: pointer to a quest 
 * - achievement_to_add: pointer to an achievement to add to the list
 * - parent_id: string that is parent achievement's id
 * 
 * Returns:
 * - SUCCESS 
 * - FAILURE 
 */
int add_achievement_to_quest(quest_t *quest, achievement_t *achievement_to_add, char *parent_id);

/* Updates a quest's status to started
 *
 * Parameter:
 * - quest: pointer to quest to be marked started
 * 
 * Returns:
 * - SUCCESS 
 * - FAILURE
 */
int start_quest(quest_t *quest);

/* Updates a quest's status to failed
 *
 * Parameter:
 * - quest: pointer to quest to be marked failed
 * 
 * Returns:
 * - SUCCESS 
 * - FAILURE
 */
int fail_quest(quest_t *quest);

/* Completes an achievement in a quest by checking if a given
 * achievement ID matches any incomplete achievements in the
 * appropriate level of the achievement tree.
 * 
 * Parameters:
 * - quest: pointer to the quest
 * - id: the string identifier of the completed achievement
 *
 * Returns:
 * - SUCCESS
 * - FAILURE
 */
int complete_achievement(quest_t *quest, char *id);

/* Checks if a quest is completed
 * 
 * Parameter:
 * - quest: pointer to the quest
 *
 * Returns:
 * - 0 if quest is incomplete
 * - 1 if quest is complete
 */
int is_quest_completed(quest_t *quest);

/* Gets a quest from the given hash table
 *
 * Parameters:
 *  quest id string
 *  pointer to quest hash table
 *
 * Returns:
 *  quest struct if successful, NULL if quest is not found
 */
quest_t *get_quest_from_hash(char *quest_id, quest_hash_t *hash_table);

/* Adds a quest to the given hash table
 *
 * Parameters:
 *  pointer to quest struct
 *  pointer to quest hash table
 *
 * Returns:
 *  SUCCESS if successful, FAILURE if failed
 */
int add_quest_to_hash(quest_t *quest, quest_hash_t *hash_table);

/* Checks a quest's status.
 *
 * Parameter:
 * - quest: pointer to a quest
 * 
 * Returns: 
 * - the quest's status code, as described in quests_structs.h
 */
int get_quest_status(quest_t *quest);

/* Returns the quest's reward item if the quest has been completed.
 *
 * Parameter:
 * - quest: pointer to a quest
 * 
 * Returns:
 * - the quest's reward item
 * - NULL if the quest is incomplete
 * 
 * Note:
 * The status of the quest should first be checked before this function is called
 */
item_t *complete_quest(quest_t *quest);
```
Quests are not fully integrated into chiventure at the moment.

Most of the work in 2021 was completed in these branches: `quests/implement-trees`, `implement_new_quest_fcts`, `quests/add-all-quests-hash`, and `quests/new_is_quest_completed` (this last one was later combined with `quests/implement-trees`)

### Potential future features
* Have different quest endpoints give different rewards, as well as intermediate rewards (AKA: move reward struct into achievements instead of in quests). We recommend starting with this. (See [Issue #1159](https://github.com/uchicago-cs/chiventure/issues/1159))
* Add a boolean "Locked/Unlocked" achievement status to allow for unordered quests, skill requirements, etc. (See [Issue #1160](https://github.com/uchicago-cs/chiventure/issues/1160))
  * This also includes major refactoring of the existing tree functionality, since they currently only allow for ordered quests
* Create a graphical/textual display of quest trees so that the player can see the objectives (See [Issue #1161](https://github.com/uchicago-cs/chiventure/issues/1161))
* Convert quest_id from long int to char* and update functions accordingly (See [Issue #1158](https://github.com/uchicago-cs/chiventure/issues/1158))
* Loading a quest from the object store - there is no functionality surrounding this currently. (See [Issue #1162](https://github.com/uchicago-cs/chiventure/issues/1162))
* Incorporating quests in the player struct (See [Issue #1163](https://github.com/uchicago-cs/chiventure/issues/1163))
* Functionality to delete all/some quests from a hash table (See [Issue #1164](https://github.com/uchicago-cs/chiventure/issues/1164))
* Fully integrate quests into chiventure
* Strengthen tests - they were just refactored and don’t totally test tree functionality (See [Issue #1165](https://github.com/uchicago-cs/chiventure/issues/1165))