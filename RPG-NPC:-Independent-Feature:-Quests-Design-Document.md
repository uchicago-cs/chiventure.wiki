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
    achievement_llist_t *achievement_list;
    item_t *reward;
} quest_t;

typedef struct quest quest_hash_t;
```

This is basically the outline of the four structs that we will be using for quests. The mission is kept as a union for now, however upon implementation this may change into a struct in itself, and each achievement is then converted into a linked list so that it can be passed into a quests struct. The quest struct is then made hashable so that each quest can be reference by a quest_id.

Besides the basic functionalities of new, init, and free there are also the following basic quest functions:
```C
/* Adds an achievement to a quest
 * returns SUCCESS OR FAILURE
 */
int add_achievement_to_quest(quest_t *quest, achievement_t *achievement_to_add);

/* Checks if a quest is complete or not, and awards the necessary award if complete
 * returns SUCCESS OR FAILURE
 */
int quest_complete(quest_t *quest);

```

We also want to be the quest struct to be part of an npc  struct so that talking to an npc would begin a quest.



