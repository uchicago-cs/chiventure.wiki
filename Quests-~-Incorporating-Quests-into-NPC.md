Our mission_t struct allows for greater NPC features on given missions. Missions will have a list of NPCs to meet and/or kill. 
```C
typedef struct mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
    npc_t *npc_to_kill;
    room_t *room_to_visit;
} mission_t;
```
We want to be able to collaborate with the NPC team in order to allow quests to be obtainable from NPCs. We want to include a list of `quest_id` and `task_t->id` into every NPC struct in something like this:

```C 

typedef struct npc_quest_node {
   char *quest_ids;
   node_t *quest_dialogue;
   npc_quest_node *next;
} npc_quest_node_t;

typedef struct npc_quest_list {
   npc_quest_node_t *head;
   int length;
} npc_quest_list_t;

typedef struct npc_task_node {
   id_list_t *task_ids;
   node_t *task_dialogue;
   npc_task_node *next;
} npc_task_node_t;

typedef struct npc_task_list {
   npc_task_node_t head;
   int length;
} npc_task_list_t;

typedef struct npc {
   /* hh is used for hashtable, as provided in uthash.h */
   UT_hash_handle hh;

   /* NPC identifier */
   char *npc_id;

   /* short description of the npc, <51 chars */
   char *short_desc;

   /* long description of the npc, <301 chars */
   char *long_desc;

   /* the npcs class */
   class_t *npc_class;

   int health;

   /* pointer to an existing convo struct */
   convo_t *dialogue;

   /* pointer to inventory hashtable */
   item_hash_t *inventory;

   /* pointer to an existing class struct */
   class_t *class;

   /* pointer to a quest with dialogue */
   npc_quest_list_t *quests;

   /* pointer to a task with dialogue */
   npc_task_list_t *tasks;

} npc_t;
```

### NPC and Quest Functionality
NPCs will either give quests or be part of the task completion. If the NPC is to give a quest, it will have an initialized list of `npc_quest_list_t` and if the NPC is to be met/killed by the player as part of a task, it will have an initialized list of `npc_task_list_t`. We already have functions that search through for quest_ids and tasks which would allow the NPC and player to match up the particular quests/tasks. When the player meets an NPC with an initialized quest_id, it will be able to receive the quest if the player has the `stat_req` for it. Once this happen, the  player may go on to meet another NPC which will have initialized tasks. If the tasks of the player's quests match with the list of tasks that the NPC has, the player can complete the quests (given they have the necessary pre_reqs).

We currently have `start_quest` and `complete_task` functions which the NPC can call on to either give a player the quest or indicate the task has been completed. Once the player is given these two functions by the NPC, the other quest functions will look at completion/failure of the tasks/quests. Below is the code for these two functions:

```C
/* Updates a quest's status to started
 *
 * Parameter:
 * - quest: pointer to quest to be started
 * - player: pointer to player starting the quest
 * 
 * Returns:
 * - SUCCESS 
 * - FAILURE
 */
int start_quest(quest_t *quest, player_t *player);

/* Completes a task in a quest for a given player
 * 
 * Parameters:
 * - task: pointer to the task
 * - player: pointer to player completing the task
 *  
 * Returns:
 * - the task's reward item
 * - NULL if the task is incomplete
 * 
 */
reward_t *complete_task(task_t *task, player_t *player);
```

### NPC Dialogue
We would like NPC dialogue to be conditional on the quest or task `prereq_t` so certain dialogue options would be triggered only if the player has the necessary prerequisites for the quest/task. The `npc_quest_t` and `npc_task_t` structs both include the dialogues that NPCs will proceed with.

For example:

Suppose an NPC had three dialogue options at a current speaking point. Such a scenario is portrayed below:

	“Good morning, traveler! I’ve got a job for someone, and it pays well. I think you might be fit for it! You’ve got to go slay the dragon on top of mountain X. Are you up for the task?

	DIALOGUE OPTIONS:
	
	I’m always up for an adventure! (Needs 30 Health (current is 23))
	Sorry, I’ll have to pass.

This dialogue would only occur if the player has the necessary prereqs. Otherwise, the dialogue could be something like this:

	“Good morning, traveler! I’ve got a job for someone, and it pays well. You currently have health 23. Come back to find me when your health reaches 30. 

	DIALOGUE OPTIONS:
	
	I’ll come back later!
	Sorry, I’ll have to pass.

We also have the function `meets_prereqs`:

```C
/* 
 * Determines whether a player meets a set of prerequisites
 * 
 * Parameter:
 * - prereq: a prerequisite object
 * - player: a player
 * 
 * Returns:
 * - true if the player meets the prerequisites, false if the player does not
 */
bool meets_prereqs(player_t *player, prereq_t *prereq);
```
The NPC function should call on `meets_prereqs` when given a quest or task. If the player does meet the prereqs, then the dialogue associated with that specific quest/task in `npc_quest_list_t` or `npc_task_list_t` will be triggered.

### With regards to the task tree:

Each quest has a doubly-linked non-binary `task_tree_t` so a player can complete tasks along multiple paths, and once one branch is complete (i.e. each task's completion status as true) a quest is complete. The NPC's task tree could just be one of these possible paths where each task directly involved the NPC, or the task tree could include a few tasks then require the player to interact with another NPC which would have the same quest_id but different task tree (a continuation of the tree).

# **Potential Future Issues:**

* Speak with NPC team on incorporating quest into their API
* Make sure quests are included in the NPC WDL
* Speak with the battle team about inclusion of battles into quests. In the `active_mission_t`, we can check if an npc has been killed by looking at the health of the `npc_to_kill` (see if it is set to zero).




