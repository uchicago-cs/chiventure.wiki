Currently, there exists a good foundation for inclusion of Quests API into chiventure, but there only exists example code in the quests directory. The other half of our group (team-a) is working on remodeling the linked list of achievements that stores missions for a quest into a tree, and will change the existing codebase to incorporate this. The current code base includes functions to create quests, achievements, and missions, but it seems that quests are on their own island and aren’t incorporated yet into the full chiventure. We want to be able to collaborate with the NPC team in order to allow quests to be obtainable from NPCs. Every NPC should have a quest function, but not every NPC would have one initialized. 

The current NPC structure is below:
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

} npc_t;
```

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

Depending on the player’s current stats as shown in game-state/stats.h, they may or may not even be able to accept the quest in the first place. We’d most likely have quick collaboration with the playerstats team as well on this.

### With regards to the linked list to trees switch:

We have determined that the optimal data structure for quests with multiple possible ways to complete is a doubly-linked non-binary tree. This way, a player can complete achievements along multiple paths, and once one branch is complete (i.e. each achievement's completion status as true) a quest is complete. The existing code is not well-documented, and we'll need to go through it more thoroughly to better understand how exactly the current infrastructure works.

# **Potential Future Issues:**

Speak with NPC team on incorporating quest into their API

Talk with playerstats team on using their existing code to create limitations on a player trying to accept a quest


Speak with the battle team about inclusion of battles into quests. Current idea for implementation: Adding an npc_t* for an npc to kill

```C
typedef struct mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
    npc_t *npc_to_kill;
} mission_u;
```

Then to check if an npc has been killed we could check to see if the health of the npc_to_kill is zero. 



