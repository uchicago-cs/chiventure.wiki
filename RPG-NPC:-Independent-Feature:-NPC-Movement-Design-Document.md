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
The following struct would hold the different npcs in a hash table, this would allow for easy access to each npc in the room. In addition to the following struct, we have also included the following two basic functions.

```C
/* Struct for addings npcs to rooms */
typedef struct npcs_in_room {
    /* hh is used for hashtable, as provided in uthash.h */
    UT_hash_handle hh;
    char *room_id;
    npc_hash_t *npc_list; //hash table storing the npcs that are in the room
    int num_of_npcs; //number of npcs in the room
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

/*
 * Returns the number of npcs in a room
 *
 * Parameters:
 *  npcs_in_room: the struct holding the npcs in the room
 *
 * Returns:
 *  int, the number of npcs in the room
 */
int get_num_of_npcs(npcs_in_room_t *npcs_in_room);
```
The function above adds an npc into the struct created above that essentially contains all the npcs that exist in a room.  This needs to be then further integrated into the room struct where the room struct will hold this specific npcs_in_room struct for each room. This would therefore contain a list of npcs that exist in the room.

### NPC movement through the world
A potential other feature we can implement would be to integrate an npc movement element in which it can movement through  adjacent rooms similar to how the player can. The primary issue with this is that often times adjacent rooms may not have the same room_tag, thus the npc will be restricted to a single room. But in the case that adjacent rooms may be of a room_tag that that particular npc_class has been associated to both room_tag, then this can facilitate movement between rooms.

For each npc we are therefore including the following `npc_mov_t' struct that addresses the movement of the npcs between rooms. This struct will holds a union determining what kind of movement the npc is participating in, and this can fall under two categories:
 - A definite path (labelled mov_def_t): this is the first case when an npc is required to move from point A to point B for a specific reason (that being for a quest, etc.). In this case the npc is merely moving from point A to point B and the movement ends at point B.
 - An  indefinite path (labelled mov_indef_t): this is the second case when an npc is simply moving through the map but without a definite end point. This is simulate the open-world so that npcs will be continuously moving through the world. In this case the npc will also hold a linked list of rooms to move through, but in addition it must have contain a hash table that holds the time that it should spend in each room in seconds.

Using these two types of movement we have created the following basic structs:
```C
/* the hash table that holds the time that the npc should be staying in each room */
typedef struct time_in_room {
    UT_hash_handle hh;
    char *room_id;
    int sec;
} time_in_room_t;

/* this is to make the struct hashable */
typedef struct time_in_room time_in_room_hash_t;

/* struct for the definite path movement for npcs */
typedef struct mov_def {
    path_llist_t *npc_path;
} mov_def_t;

/* the struct for the indefinite path movement for npcs */
typedef struct mov_indef {
    path_llist_t *npc_path;
    time_in_room_hash_t *room_time;
} mov_indef_t;

/* the union that holds either the definite or indefinite movement */
typedef union npc_mov_types {
    mov_def_t *mov_def;
    mov_indef_t *mov_indef;
} npc_mov_types_u;

typedef enum mov_type {
   MOV_DEF, MOV_INDEF
} mov_type_e;

/* the main struct that deals with the movement of an npc */
typedef struct npc_mov {
    char *npc_id;
    npc_mov_types_u *npc_mov_type;
    mov_type_e mov_type; //an enum saying which type of movement the npc is doing, this is purely to simplyify the implementation
    char *track;
} npc_mov_t;
```

With these structs there are obviously the main new, init, and free structs, there are also the following functions that we will need to implement as well:
```C
/* extend_path_def()
 * adds a room to the path that the npc will travel through, ONLY when the npc is has a definite path
 * this essentially changes the destination point of the path
 * returns SUCCESS or FAILURE
 */
int extend_path_def(npc_mov_t *npc_mov, room_t *room_to_add);

/* extend_path_indef()
 * adds a room to the path that the npc will travel through, ONLY when the npc is has a indefinite path
 * returns SUCCESS or FAILURE
 */
int extend_path_indef(npc_mov_t *npc_mov, room_t *room_to_add, int time);

/* reverse_path()
 * reverses the path, so that the npc goes back to where it started
 * returns SUCCESS or FAILURE
 */
int reverse_path(npt_mov_t  *npc_mov);

/* change_time_in_room()
 * changes the time spent in a certain room by and npc, ONLY Possible when the npc has an indeinfite path
 * returns SUCCESS or FAILURE
 */
int change_time_in_room(npc_mov_t  *npc_mov, room_t *room_to_change, int time);

/* track_room()
 * returns the room_id of the room that the npc is currently in
 */
char* track_room(npc_mov_t *npc_mov);

/* auto_gen_movement()
 * automatically allows npcs to randomly move through adjacent rooms,
 * while spending an arbitrary time in each room
 */
npc_mov_t *auto_gen_movement(npc_t *npc, room_t *starting_room);
```

Note that the  final function is more comlpex and therefore may require helper functions.

### NPC movement within a room [tentative]
Another potential feature that we could implement as a part of NPC movement would be position of an NPC in a specific room, or movement of NPCs within the room. Requirements for such a feature could be:
* Storing the position of an NPC relative to a landmark in a room (possibly the door/entrance) and storing the path of its motion relative to that
* A tag (possibly an enum) that reflects whether the NPC is one that moves or stays stationary

This sub-feature would essentially depend on the complexity of the room implementation and can be thought of in a later sprint if necessary.

For now this is a very tentative design of how to implement npc spawn in rooms and npc movement between rooms, but further discussion between the npc team and rpg open-world team would provide added clarification of whether such ideas would fit with their design and implementation.
 