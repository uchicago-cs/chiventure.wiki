This page specifies the structures and functionality of the quests module.

## Version 3.0 (Spring 2022)
Quest functionality and structs have drastically changed, so that quests can actually work and be integrated into Chiventure.
<details>
<summary>Quest Functionality</summary> 

```C
/* Adds a task to a quest
 * returns SUCCESS OR FAILURE
 */
int add_task_to_quest(quest_t *quest, task_t *task_to_add);

/* Starts a quest
 * returns SUCCESS or FAILURE
 */
int start_quest(quest_t *quest);

/* Checks the status of a quest
 * returns status code for various status in the quest:
 * 0: quest has been completed
 * 1: quest has been started but not completed
 * 2: quest has not been started
 */
int quest_status(quest_t *quest);

/* Checks if a player completed a given quest and updates the 
 * reference to the quest in the player's quest table accordingly
 * 
 * Parameter:
 * - quest: pointer to the quest
 * - player: pointer to player with the quest
 *
 * Returns:
 * - false if quest is incomplete
 * - true if quest is complete
 */
bool is_quest_completed(quest_t *quest, player_t *player);

/* Checks if a player completed a given rask and updates the 
 * reference to the task in the player's task table accordingly
 * 
 * Parameter:
 * - task: pointer to the task
 * - player: pointer to player with the task
 *
 * Returns:
 * - false if task is incomplete
 * - true if task is complete
 * 
 * Note: Currently always returns true assuming there's no error, as the 
 *       current mission system makes checking essentially impossible.
 *       Once quest prerequisites are added, this function must be updated
 *       to add this functionality.
 */
bool is_task_completed(task_t *task, player_t *player);

/* Gets a task from the given hash table
 *
 * Parameters:
 *  id: the task's id string
 *  hash_table: a hashtable of quests, ideally from game_state
 *
 * Returns:
 *  task struct if successful, NULL if task is not found
 */
task_t *get_task_from_hash(char *id, quest_hash_t *hash_table);

/* Adds a quest to the given hash table
 *
 * Parameters:
 *  quest: pointer to quest struct
 *  hash_table: pointer to a hashtable of quests, ideally from game_state
 *
 * Returns:
 *  SUCCESS if successful, FAILURE if failed
 */
int add_quest_to_hash(quest_t *quest, quest_hash_t **hash_table);


/* Gets a player quest from the given hash table
 *
 * Parameters:
 *  quest_id: the quest's id string
 *  hash_table: a hashtable of player_quests from the player
 *
 * Returns:
 *  player_quest struct if successful, NULL if the quest is not found
 */
player_quest_t *get_player_quest_from_hash(char *quest_id, player_quest_hash_t *hash_table);

/* Gets a player task from the given hash table
 *
 * Parameters:
 *  id: the task's id string
 *  hash_table: a hashtable of player_tasks from the player
 *
 * Returns:
 *  player_task struct if successful, NULL if the task is not found
 */
player_task_t *get_player_task_from_hash(char *id, player_task_hash_t *hash_table);

/* Adds a player quest to the given hash table
 *
 * Parameters:
 *  quest: pointer to quest struct
 *  hash_table: pointer to player quest hash table
 *  completion: the completion status of the quest
 *
 * Returns:
 *  SUCCESS if successful, FAILURE if failed
 */
int add_quest_to_player_hash(quest_t *quest, player_quest_hash_t **hash_table, int completion);

/* Adds a player task to the given hash table
 *
 * Parameters:
 *  tasj: pointer to task struct
 *  hash_table: pointer to player task hash table
 *
 * Returns:
 *  SUCCESS if successful, FAILURE if failed
 */
int add_task_to_player_hash(task_t *task, player_task_hash_t **hash_table);

/* Checks a quest's status.
 *
 * Parameter:
 * - quest: pointer to a quest
 * - player: pointer to player with the quest
 * 
 * Returns: 
 * - the quest's completion for the given player
 */
int get_player_quest_status(quest_t *quest, player_t *player);

/* Checks a task's status.
 *
 * Parameter:
 * - task: pointer to a task
 * - player: pointer to player with the task
 * 
 * Returns: 
 * - the task's completion for the given player (true = complete, false = incomplete)
 */
bool get_player_task_status(task_t *task, player_t *player);

/* Returns the quest's reward item if the quest has been completed.
 *
 * Parameter:
 * - quest: pointer to a quest
 * - player: pointer to player completing the quest
 * 
 * Returns:
 * - the quest's reward item
 * - NULL if the quest is incomplete
 * 
 * Note:
 * The status of the quest should first be checked before this function is called
 */
reward_t *complete_quest(quest_t *quest, player_t *player);

/*
 * Traverses the task tree to find the task with the
 * given string identifier along a valid quest path.
 *
 * Parameters:
 * - tree: pointer to the task tree to be traversed
 * - id: pointer to a string identifier for the desired task
 *
 * Returns:
 * - pointer to the desired task, OR
 * - NULL if task cannot be found along a valid path
 *
 * Note: tasks must be completed in order according to this
 *       traversal. Only one task on each level can be completed,
 *       so this "locks" a user into a path once they've begun
 *       completing tasks.
 */
task_t *find_task_in_quest(task_tree_t *tree, char *id);

/*
 * Adds an id to an id_list
 *
 * Parameters:
 * - id_list: The id_list getting added to
 * - id: A pointer to a string id getting added
 * 
 * Returns:
 * - SUCCESS if successfully added
 * - FAILURE if something went wrong
*/
int id_list_add(id_list_t *id_list, char *id);

/*
 * Adds a quest id to a prereq's quest id list
 *
 * Parameters:
 * - prereq: The prereq getting added to
 * - quest_id: A pointer to a string id getting added
 * 
 * Returns:
 * - SUCCESS if successfully added
 * - FAILURE if something went wrong
*/
int prereq_add_quest(prereq_t *prereq, char *quest_id);

/*
 * Adds a task id to a prereq's task id list
 *
 * Parameters:
 * - prereq: The prereq getting added to
 * - task_id: A pointer to a string id getting added
 * 
 * Returns:
 * - SUCCESS if successfully added
 * - FAILURE if something went wrong
*/
int prereq_add_task(prereq_t *prereq, char *task_id);

/* Returns the task's reward item if the task has been completed.
 *
 * Parameter:
 * - task: pointer to a task
 * - player: pointer to player completing the task
 * 
 * Returns:
 * - the task's reward item
 * - NULL if the task is incomplete
 * 
 * Note:
 * The status of the task should first be checked before this function is called
 */
reward_t *complete_task(task_t *task, player_t *player);


/* returns the hash after deleting one or all quest.
 *
 * Parameter:
 * - pointer to a hash table
 * - quest ID, 
 * 
 * Returns:
 * - 0 if the removal was failure, 1 if successful 
 */
int remove_quest_in_hash(quest_hash_t *hash_table, char *quest_id);


/* returns the hash after deleting one or all quest.
 *
 * Parameter:
 * - pointer to a hash table
 * 
 * Returns:
 * - 0 if the removal was failure, 1 if successful 
 */
int remove_quest_all(quest_hash_t *hash_table);
```
</details>

<details>

<summary>Mission</summary> 
We made several changes to the mission component of quests. The major redesign of mission is that we have removed the distinction between active and passive missions. Active missions is now just "mission"  

```c
/*
 * This struct represents a mission.
 *
 * Components:
 *  item_to_collect: an item to collect
 *  npc_to_meet: an npc to meet
 *  npc_to_kill: an npc to kill
 *  room_to_visit: a room to visit
 * 
 * Note: Only one of these can be active (not NULL) at a time
 */
typedef struct mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
    npc_t *npc_to_kill;
    room_t *room_to_visit;
} mission_t;

```

</details>

<details>

<summary>Task</summary> 
Task, previously known as achievements was also changed a lot this quarter. 

```c
/* 
 * This struct represents a task.
 * 
 * Components:
 *  mission: mission to be completed
 *  id: string identifier for the task
 *  reward: reward for completing the task.
 */
typedef struct task {
    mission_t *mission;
    char *id;
    reward_t *reward;
    prereq_t *prereq;
} task_t;

/*
 * This is a non-binary tree struct of tasks (to replace linked list)
 *
 * Components:
 *  task: task in tree
 *  parent: parent node of task
 *  rsibling: the nearest right-hand sibling of the task node
 *  lmostchild: the leftmost child of the task node
 */
typedef struct task_tree {
    task_t *task;
    struct task_tree *parent;
    struct task_tree *rsibling;
    struct task_tree *lmostchild;
} task_tree_t;

```

</details>





## Version 2.0
As of spring 2021, quest functionality has changed significantly since the original design. Quests utilize a doubly-linked non-binary tree of tasks to allow for multiple pathways of completion. 

### Structs used for quests
<details> 
<summary>Missions</summary>
Missions are distinguished between passive and active. A passive mission is one that the player doesn't actively pick up from an NPC, or other sources. An active mission is one that the player actively searches for in the chiventure landscape. Previously, a quest was only to visit an NPC or collect an item, but we wanted to branch out more and offer more quest opportunities, like visiting a room or killing an NPC (maybe a dragon!). Both types of missions are included in the union type.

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
```
</details>
<details>
<summary>Tasks</summary>
Quests are currently implemented as a doubly-linked non-binary tree of tasks. Previously tasks were structured as a linked list, requiring the player to complete each task in order to complete the quest. With a doubly-linked tree, we now have the ability for the player to follow multiple pathways within a quest. This structure will allow us to progress down the tree to reach further tasks, climb back up the tree to reach other quest paths, and traverse across the tree to take different paths within a subquest. The quest can be finished only if a branch were completed and would not necessarily require every possible task to be finished. Currently, the structure is designed so players must stay on the branch they choose and cannot go back or change their path. Tasks presently must be completed **in order** going from the root to any leaf of the tree to complete a quest.

```C
typedef struct task {
    mission_t *mission;
    char *id;
    bool completed;     //0 is not completed, 1 is completed
} task_t;

typedef struct task_tree {
    task_t *task;
    struct task_tree *parent;     //parent node of task
    struct task_tree *rsibling;     //the nearest right-hand sibling of the task node
    struct task_tree *lmostchild;     //the leftmost child of the task node
} task_tree_t;
```

### Simple Visualization + Pros and Cons:

```
Quest
 |
 p1 ----- p2 ------ p3 ---- p4  
 |        |         |       |
 p1       p2        p3      p4
          |                 |
          p2a - p2b         p4
```
[Source](https://stackoverflow.com/questions/16877427/how-to-implement-a-non-binary-tree)

As shown in the visualization, this data structure allows quests to branch into multiple different paths at any point. This is a huge improvement over the original linked list structure which only allowed a single path. Still, depending on the operations supported by this data structure, it may not be the most efficient solution. Once it is initialized, the size of a quest tree will remain constant, since quests generally don't change once they are given to the player (even if the ability to add more tasks to a quest after assignment to the player is added, there is never a situation where the previously assigned quests will change and where the horizontal linked list in the diagram will change size after initialization). Becuase of this, the extra capability of being able to add tasks to the quest tree due to the linked aspect of this data structure isn't useful, and is not worth the potential performance cost of search functions in linked data structures. Since Chiventure is a text-based adventure game engine and not an engine for a real-time game where framerate would make a massive impact, minor performance issues like this aren't the end of the world, so replacing this structure shouldn't be a priority. Still, it should be kept in mind for future improvements.
</details>
<details>
<summary>Rewards and Stat Requirements</summary>
The current reward struct allows a quest to offer XP in addition to an item when completing a quest. Currently, the `stat_req` makes it so that the player cannot access the quest at all from wherever they might be able to get the quest until they reach the stats requirement on the quest.

```C
typedef struct reward {
   int xp;
   item_t *item;
} reward_t;

typedef struct stat_req {
    int hp;
    int level;
} stat_req_t;
```
</details>
<details>
<summary>Quest and Hash Table</summary>
The structure for the quest includes all the previous structures. `quest_hash_t` makes the quest hashable and identifiable by a `quest_id`.

```C
typedef struct quest  {
    UT_hash_handle hh;
    long int quest_id;
    task_tree_t *task_tree;
    reward_t *reward;
    stat_req_t *stat_req;
    int status;  
} quest_t;

typedef struct quest quest_hash_t;
```
</details>

### Quest Functionality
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

/* Adds an task to the tree given an parent tree id
 *
 * Parameters:
 * - quest: pointer to a quest 
 * - task_to_add: pointer to a task to add to the list
 * - parent_id: string that is parent task's id
 * 
 * Returns:
 * - SUCCESS 
 * - FAILURE 
 */
int add_task_to_quest(quest_t *quest, task_t *task_to_add, char *parent_id);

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

/* Completes an task in a quest by checking if a given
 * task ID matches any incomplete tasks in the
 * appropriate level of the task tree.
 * 
 * Parameters:
 * - quest: pointer to the quest
 * - id: the string identifier of the completed task
 *
 * Returns:
 * - SUCCESS
 * - FAILURE
 */
int complete_task(quest_t *quest, char *id);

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
Most of the work in 2021 was completed in these branches: `quests/implement-trees`, `implement_new_quest_fcts`, `quests/add-all-quests-hash`, and `quests/new_is_quest_completed` (this last one was later combined with `quests/implement-trees`)

## Version 1.0
In the original design, quests were purely achieved through interacting with NPCs. They were limited to merely interacting and collecting items as opposed to including battle mechanisms as well. The goal was to have the quest struct as part of an NPC struct, so starting a quest would be integrated into the dialogue trees of NPCs. If the player responds accept to a quest, this initiates the start_quest function. This will have a similar means to initiating a battle in the game.  

<details>
<summary>Original Quest Structs</summary>
Quests utilized a linked list of tasks that must be unlocked in order. The mission was a union, and each task was converted into a linked list, so it could be passed through the quest struct. The quest struct was made hashable so that each quest can be referenced by a quest_id.

Below is the rough design of each of these elements:

```C
typedef union mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
} mission_u;

typedef struct task {
    mission_u mission;
    bool completed;
} task_t;

typedef struct task_llist {
    task_t *task;
    struct task_llist *next;
} task_llist_t;

typedef struct quest  {
    UT_hash_handle hh;
    char* quest_id;
    task_llist_t *task_list;    //linked list struct holding a list of tasks that make up a quest
    item_t *reward;    //reward of the quest is an item
    int progress;    //0 if quest is started, 1 if in progress, 2 if completed
} quest_t;

typedef struct quest quest_hash_t;
```
</details>
<details>
<summary>Quest Functions</summary>
Besides the basic functionalities of new, init, and free there are also the following basic quest functions:

```C
/* Adds a task to a quest
 * returns SUCCESS OR FAILURE
 */
int add_task_to_quest(quest_t *quest, task_t *task_to_add);

/* Starts a quest
 * returns SUCCESS or FAILURE
 */
int start_quest(quest_t *quest);

/* Checks the status of a quest
 * returns status code for various status in the quest:
 * 0: quest has been completed
 * 1: quest has been started but not completed
 * 2: quest has not been started
 */
int quest_status(quest_t *quest);

/* Rewards the prize to the player once the quest has been completed
 * returns an item (possible to be added into the inventory of the player
 */
item_t *quest_completed(quest_t *quest);
```
</details>