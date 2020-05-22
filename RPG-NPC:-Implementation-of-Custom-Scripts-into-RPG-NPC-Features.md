# Overview
Following a meeting with the custom scripts team, who approached us with what they have been implementing with the lua framework that they have created, our team wants to see what opportunities may exist for custom scripts to  work on features that our team has created. For now there are two key features and possible room for involvement, they are: npc room management and quests.
## NPC Room Management
For now we only feature one key struct in this feature which is:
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

With the implementation of 
```
This is further explained in the following feature design wiki: https://github.com/uchicago-cs/chiventure/wiki/RPG-NPC:-Independent-Feature:-NPC-Movement-Design-Document
## Quests
For quests there are many more structs that are required for the feature of which many seem to be potentially implementable with Lua. A full description of each struct can be found on the following wiki: https://github.com/uchicago-cs/chiventure/wiki/RPG-NPC:-Independent-Feature:-Quests-Design-Document