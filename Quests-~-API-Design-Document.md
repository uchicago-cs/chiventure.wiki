This is a design document detailing what we would like to experiment with in the next sprint. First, we are interested in delving into game-state/player.h and storing a current tree of quests that the player has there. In particular, we think that the player struct could potentially look like this:

```C
/* A player in game */
typedef struct player {
   /* hh is used for hashtable, as provided in uthash.h*/
   UT_hash_handle hh;

   char *player_id;
   int level;
   int health;
   int xp;
   class_t *player_class;
   item_hash_t *inventory;
   quest_hash_t *quests;
} player_t;
```
Notice the addition of `quest_hash_t *quests`. This will let quests finally be incorporated into chiventure. As the player explores the area, they will add the quests they pick up along the way there.

We have talked with the NPC team about quest handouts from NPCs through dialogue, and this seems like a promising idea. The team was working on dialogue during this sprint, so we expect more progress to be made here next week.

Another idea we wanted to experiment with is splitting up the current `mission_t` struct into two parts: `passive_mission_t` and `active_mission_t`. Drafted structs are below:

```C
typedef struct passive_mission{
    int *xp;
    int *levels;
    int *health;
} passive_mission_t;

typedef struct active_mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
    npc_t *npc_to_kill;
    room_t  *room_to_visit;
} active_mission_t;
```

What exactly does this mean? A passive mission is one that the player doesn't actively pick up from an NPC, or other sources. As a basic start, we thought this might look like xp, level, and health milestones stored in linked lists. Once one is completed, the front pointer would simply be updated and the next milestone would be at the front of the list. An active mission is one that the player actively searches for in the chiventure landscape. Previously, a quest was only to visit an NPC or collect an item, but we wanted to branch out more and offer more quest opportunities, like visiting a room or killing an NPC (maybe a dragon!). We would distinguish these two types of missions in a union type described below:

```C
typedef union mission {
    active_mission a_mission;
    passive_mission p_mission;
} mission_u;
```
The achievement struct would also be updated accordingly:

```C
/* 
 * This union represents an achievement.
 */
typedef struct achievement {
    mission_u mission;
    bool completed;     //0 is not completed, 1 is completed
} achievement_t;
```
Notice the new `mission_u mission` union type instead of a simple mission struct. Also to branch out on rewards for completing a quest, a quest can now offer XP in addition to an item when completing a quest. This new reward struct is below:

```C
typedef struct reward{
   int xp;
   item_t *item;
} reward_t;
```

Then, the quest struct itself would be updated to reflect the new reward struct:

```C
/* 
 * This is the hashable struct for a quest 
 * Elements:
 * quest_id: the id of the quest
 * achievement_list: linked list struct holding a list of
 *                   achievements that make up a quest
 * reward: reward of the quest is an item
 * status: -1: failed quest
 *         0: quest has not been started
 *         1: quest has been started but not completed
 *         2: quest has been completed
 */
typedef struct quest  {
    UT_hash_handle hh;
    long int quest_id;
    achievement_llist_t *achievement_list;
    reward_t *reward;
    int status;  
} quest_t;
```

We are also interested in exploring stats requirements for a mission. How the player acquires the mission could go one of two ways, and we plan on using the sandbox to experiment with this:

1. The player is granted the task upon request wherever they acquire it, and can only actually have the quest be active in their quest tree once they meet the prerequisites, which might be convenient so that they don't have to go circle around to the NPC that is handing out the quest, and can work on the stats requirement as they go.
2. The player cannot access the quest at all from wherever they might be able to get the quest until they reach the stats requirement on the quest.

Implementing a hash table of every quest in the game

We already have a UT_hash_handle within the Quest struct but it currently does not have the functionality or implementation to actually be stored in a quest hash table.We plan use the current implementation of player, item, and room hashes as a guide to create our initial implementation. Here are our planned steps to design the quest hash table functionality:

1. Add a quest_hash_t *all_quests to the game struct
```C
typedef struct game {
    /* an iteratable hashtable of players */
    /* using the macros provided in uthash.h */
    /* the expected size is 1 for single player games but this can change */
    player_hash_t *all_players;

    /* an iteratable hashtable of rooms */
    /* using the macros provided in uthash.h */
    room_hash_t *all_rooms;

    /* an iteratable hashtable of items */
    /* using the macros provided in uthash.h */
    item_hash_t *all_items;

    quest_hash_t *all_quests;
};
```

2. Create a load_quest.c file within src/wdl/src/ with the following function:
 add_quests_to_game(obj_t* doc, game_t *g);
    This function would call extract_objects(doc, "QUESTS") to extract the parsed quest objects
    Then it would iterate through the quests using HASH_ITER and each iteration would call add_quest_to_game(g, quest);

We want this function to be called when a game is being loaded in so we plan to have it called by the load_yaml_game function:
   
```C
/* See load_game.h for documentation */
game_t *load_yaml_game(obj_t *big_document)
{
    int rc;
    game_t *game = create_game(big_document);

    // call functions that parse items, actions, rooms, and game attributes
    // into a game pointer
    rc = add_rooms_to_game(big_document, game);
    if(rc != SUCCESS)
    {
        fprintf(stderr, "Error adding rooms to game.\n");
        return NULL;
    }

    rc = add_quests_to_game(big_document, game);
    if (rc != SUCCESS)
    {
        fprintf(stderr, "Error adding quests to game.\n");
        return NULL;
    }
}
```
3. Add add_quest_to_game(obt_t* doc, quest_t* q); to game_state/game.c
    This function is called by add_quests_to_game, this function uses HASH_FIND to check if the quest has already been added to all_quests in the game struct and if not adds it using HASH_ADD_KEYPTR.
