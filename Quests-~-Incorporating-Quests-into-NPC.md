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

   /* pointer to a quest_id */
   quest_id *quests;

   /* pointer to a task_t */
   task_t *tasks;

} npc_t;
```

### NPC and Quest Functionality
NPCs will either give quests or be part of the task completion. If the NPC is to give a quest, it will have an initialized list of `quest_id` and if the NPC is to be met/killed by the player as part of a task, it will have an initialized list of `task_t`. We already have functions that search through for quest_ids and tasks which would allow the NPC and player to match up the particular quests/tasks. When the player meets an NPC with an initialized quest_id, it will be able to receive the quest if the player has the `stat_req` for it. Once this happen, the  player may go on to meet another NPC which will have initialized tasks. If the tasks of the player's quests match with the list of tasks that the NPC has, the player can complete the quests (given they have the necessary pre_reqs).

We currently have `start_quest` and `complete_task` functions which the NPC can call on to either give a player the quest or indicate the task has been completed. Once the player is given these two functions by the NPC, the other quest functions will look at completion/failure of the tasks/quests. Below is the code for these two functions:
```C
int start_quest(quest_t *quest, player_t *player)
{
    assert(quest != NULL);
    assert(player != NULL);

    int rc = add_quest_to_player_hash(quest, &player->player_quests, 1); // 1 means the quest started, should be replaced when completion status is replaced with enums
    assert(rc == SUCCESS);
    player_quest_t *test = get_player_quest_from_hash(quest->quest_id, player->player_quests);
    task_tree_t *cur = quest->task_tree;
    while(cur) {
        assert(add_task_to_player_hash(cur->task, &player->player_tasks) == SUCCESS);
        cur = cur->rsibling;
    }   

    return SUCCESS;
}

reward_t *complete_task(task_t *task, player_t *player)
{
    if (get_player_task_status(task, player) == true)
        return task->reward;
    else
        return NULL;
}
```

### NPC Dialogue

It would be interesting to include starting a quest inside of the existing conversation struct, and in particular, the node_t typedef struct:

```C 
typedef struct node {
   char *node_id;
   char *dialogue;
   int connection_count;
   edge_hash_t *edges;
} node_t;
```

This is a single node in the double linked list of nodes, and we foresee that we could include an uninitialized quest inside nodes, and only initialize it if a character dialogue has a potential quest. It would also be interesting to see how a players stats could also be incorporated in this, for example:

Suppose an NPC had three dialogue options at a current speaking point. Such a scenario is portrayed below:

	“Good morning, traveler! I’ve got a job for someone, and it pays well. I think you might be fit for it! You’ve got to go slay the dragon on top of mountain X. Are you up for the task?

	DIALOGUE OPTIONS:
	
	I’m always up for an adventure! (Needs 30 Health (current is 23))
	Sorry, I’ll have to pass.

With an initialized quest struct, the NPC's struct should include the necessary stat reqs and several tasks initialized. The NPC does not need to have an entire tree initialized, just the tasks that the player must complete with the specific NPC (NPCs that are part of the active mission). When the player encounters an NPC, they should have matching `quest_id` before proceeding with the completion of the quest. Depending on the player’s current stats as shown in game-state/stats.h, they may or may not even be able to accept the quest in the first place. We would also need to check the player's stats with the `stat_req_t` that is initialized in the NPC's quest. 

Another option would be to first initialize the NPC's quest struct then build dialogue from that. The NPC's dialogue options will be constructed based on the already initialized quest struct and could incorporate elements of the `quest_id` or the id of the specific task, both of which are in the form of strings. The same sort of dialogue (like example above) would occur and we would need to check if the player stats and quest stat_reqs match along with checking the quest_id for both.


### With regards to the linked list to trees switch:

Each quest has a doubly-linked non-binary `task_tree_t` so a player can complete tasks along multiple paths, and once one branch is complete (i.e. each task's completion status as true) a quest is complete. The NPC's task tree could just be one of these possible paths where each task directly involved the NPC, or the task tree could include a few tasks then require the player to interact with another NPC which would have the same quest_id but different task tree (a continuation of the tree).

# **Potential Future Issues:**

* Speak with NPC team on incorporating quest into their API
* Make sure quests are included in the NPC WDL
* Speak with the battle team about inclusion of battles into quests. In the `active_mission_t`, we can check if an npc has been killed by looking at the health of the `npc_to_kill` (see if it is set to zero).




