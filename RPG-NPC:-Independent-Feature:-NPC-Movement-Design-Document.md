# Overview
This document will cover a rough design of any features that the rpg-npc team will be working on independently. These features have been established following inter-team discussions upon which we have been able to delineate which features/tasks should be worked upon by each team and where there are dependencies. The features described in this document will later be integrated into another team's feature, for example the npc movement feature is ultimately part of the rpg open-world module.

# Features
## NPCs in the open world
Following a meeting with the rpg open-world team  it is clear that the ultimate goal is to create an auto-generating room function that loads with items and npc that fit the specification of that room. It appears that the npc openworld team is using a hash table to store the paths accessible to that room, as well as tag that classifies what kind of room it is. Based on this we can create a tentative design as to how we wish to generate npcs in the correct rooms, as well as implement some sort of movement of npcs between adjacent rooms (given that the npc has the status/class to move between the two adjacent rooms).

For the moment, the npc team has provided an npc struct as such:
```C
/* A non-playable character in game */
typedef struct npc {
    /* hh is used for hashtable, as provided in uthash.h */
    UT_hash_handle hh;
    char *npc_id;
    int health;
    convo_t *dialogue; // placeholder for incoming dialogue module
    item_hash_t *inventory;
} npc_t;

 typedef struct npc npc_hash_t;
```
A comprehensive description of the npc struct can be found in the following wiki:
https://github.com/uchicago-cs/chiventure/wiki/NPC-Design-and-Planning

Additionally, the open-world team have roughly defined the following struct for a room:
```C
typedef enum room_tag { LIBRARY, DUNGEON, OPEN_FIELD } room_tag_t;

typedef struct room {
	/* hh is used for hashtable, as provided in uthash.h */
	UT_hash_handle hh;
	room_tag_t room_tag;
	char *room_id;
	char *short_desc;
	char *long_desc;
	item_list_t *items;
	path_hash_t *paths;
} room_t;
```
The entirety of these struct definitions can be found here: https://github.com/uchicago-cs/chiventure/blob/openworld/sample-generation/include/openworld/sample_rooms.h

### Spawning NPCs in rooms
Each room is associated with a `room_tag` which specifies what type of room it is, similarly each npc has a enum that specifies their class `npc_class`. The first step would be to associate an `npc_class` with a `room_tag` (but note that an `npc_class` can be associate with several different `room_tag`s). Therefore some struct and function similar to the following:

```C
/* Struct that contains all the npcs in a given room with room_id */
typedef struct npcs_in_room {
    /* hh is used for hashtable, as provided in uthash.h */
    UT_hash_handle hh;
    char *room_id;
    npc_hash_t *npc_list; //hash table storing the npcs that are in the room
} npcs_in_room_t;

typedef struct npcs_in_room npcs_in_room_hash_t;

/* Adds an npc to the given npcs_in_room
 *
 * Parameters:
 *  npcs_in_room_t: pointer to the npcs_in_room struct
 *  npc_t: pointer to an npc
 *
 * Returns:
 *  SUCCESS if successful, FAILURE if an error occured.
 */
int add_npc_to_room(npcs_in_room_t *npcs_in_room, npc_t *npc);
```
The function above adds an npc into the struct created above that essentially contains all the npcs that exist in a room.  This needs to be then further integrated into the room struct where the room struct will hold this specific npcs_in_room struct for each room. This would therefore contain a list of npcs that exist in the room.

### NPC movement through the world
A potential other feature we can implement would be to integrate an npc movement element in which it can movement through  adjacent rooms similar to how the player can. The primary issue with this is that often times adjacent rooms may not have the same room_tag, thus the npc will be restricted to a single room. But in the case that adjacent rooms may be of a room_tag that that particular npc_class has been associated to both room_tag, then this can facilitate movement between rooms.

This would certainly require more engineering given that it would require first identifying the room_tags of each of the adjacent rooms and then determining whether the room_tags of the adjacent rooms are associated to the player_class of the npc. And if so then the npc has the ability to move (but this raises the question: when should the npc be moving rooms? Maybe at regular time intervals? Or after a certain event? Or randomly?)

Potentially it could be broken into the following very high level functions (this is purely tentative):
```C
/*
Would return various integers to indicate the status of different results.
For example:
   0 indicates not able to move
   1 indicates able to move to room "north"
   2 indicates able to move to room "south"
   etc.
*/
int npc_can_move(room_t orig_room, npc_t npc_to_move);

/*
Would also return various integers to indicate the status of different results,
the function will also move the npc to the destination room if successful.
For example:
   0 indicates successful move
   ...
*/
int move_npc(room_t orig_room, npc_t npc_to_move);
```

### NPC movement within a room [tentative]
Another potential feature that we could implement as a part of NPC movement would be position of an NPC in a specific room, or movement of NPCs within the room. Requirements for such a feature could be:
* Storing the position of an NPC relative to a landmark in a room (possibly the door/entrance) and storing the path of its motion relative to that
* A tag (possibly an enum) that reflects whether the NPC is one that moves or stays stationary

This sub-feature would essentially depend on the complexity of the room implementation and can be thought of in a later sprint if necessary.



For now this is a very tentative design of how to implement npc spawn in rooms and npc movement between rooms, but further discussion between the npc team and rpg open-world team would provide added clarification of whether such ideas would fit with their design and implementation.
 