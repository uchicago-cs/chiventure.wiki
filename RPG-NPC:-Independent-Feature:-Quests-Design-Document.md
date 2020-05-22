# RPG NPC Quest Design Document
This document will outline a relatively basic design outline of how to implement quests in the chiventure architecture. To keep the process simple initially, we will limit quests to merely interacting and collecting items as opposed to including battle mechanisms as well. This is purely to keep the scope of quests within a reasonable scope within the sprint.

## Quest Features
### Structuring of a Quest
On a high level we are planning on structuring a quest as a mere linked list of so-called achievements that must be unlocked in order. Below is the rough design of each of these elements:
```C
typedef union mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
} mission_u;

typedef struct achievement {
    mission_u mission;
    bool completed;
} achievement_t;

typedef struct achievement_llist {
    achievement_t *achievement;
    struct achievement_llist *next;
} achievement_llist_t;

typedef struct quest  {
    UT_hash_handle hh;
    char* quest_id;
    achievement_llist_t *achievement_list;    //linked list struct holding a list of achievements that make up a quest
    item_t *reward;    //reward of the quest is an item
    bool started;    //true if the quest has been started
    bool completed;    //true if the quest has been completed
} quest_t;

typedef struct quest quest_hash_t;
```

This is basically the outline of the four structs that we will be using for quests. The mission is kept as a union for now, however upon implementation this may change into a struct in itself, and each achievement is then converted into a linked list so that it can be passed into a quests struct. The quest struct is then made hashable so that each quest can be referenced by a quest_id.

Besides the basic functionalities of new, init, and free there are also the following basic quest functions:
```C
/* Adds an achievement to a quest
 * returns SUCCESS OR FAILURE
 */
int add_achievement_to_quest(quest_t *quest, achievement_t *achievement_to_add);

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

We also want to be the quest struct to be part of an npc struct so that talking to an npc would begin a quest. Starting a quest, therefore, should be integrated into the dialogue trees of the npcs, so for example if the player responds accept to a quest, this initiates the star_quest function. This will have a similar means to initiating a battle in the game.  

### Potential Future Features
Our current design (and implementation) of quests is simplistic by design, leaving room for several additional features that can be implemented in future sprints or development cycles. Below is a list of such features, broadly in increasing order of expected complexity of implementation.

1. The ability to have more types of rewards (possibly even multiple items- how do we keep it open ended?)
2. The ability to have skill-based restrictions before allowing a player to attempt a quest.
3. Completely integrate battles as missions for the quest.
4. Coordinate quest stages based on rooms.
5. The current implementation includes missions/achievements that must be completed in order to finish a quest. However, this is in the form of a linked list, eliminating the possibility of completing a quest in multiple ways (a tree of missions). A future implementation could expand to include multiple paths to completing the same quest.


