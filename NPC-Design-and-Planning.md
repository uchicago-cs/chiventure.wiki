# NPC Design and Planning
#### team-npc: Lily Ehsani, Sadrac Camacho Guitierrez, Keith Heinz, Val Muhalia, Alex Sun
***
## Introduction
This document will outline how existing interfaces of Chiventure will be used to create non-playable characters, and how new modules will be designed to implement and future-proof NPCs.
***
## Important Existing Interfaces
#### game.h
- game struct includes iteratable hash tables for players, rooms, and items

#### item.h
- item struct includes hash handle, string id, string short description, string long description, hash table of actions, and hash table of attributes
- attribute struct includes hash handle, string id, tag, and value (union of types to be loaded from WDL/used by action management)

#### player.h
- player struct includes hash handle, string id, int level, int health, int xp, hash table of items inventory
***
## New NPC Module
#### npc.h
NPC struct should include:
- hash handle
- string id
- dialogue tree hash table
- item hash table inventory
- int health

Code mockup:
``` C
typedef struct npc {
    UT_hash_handle hh;
    char *npc_id;
    int health;
    dialogue_tree_hash_t *dialogues;
    item_hash_t *inventory;
} npc_t;
```

Also considering:
- item corpse (to be dropped when health <= 0)
- enum category (hostile, friendly, merchant, etc)
- See  https://docs.google.com/document/d/1g5NAXelgCi4JqmNQ2aAC_t-eAh8PnLgcUzSfG42Qmo4/edit?usp=sharing for more potential features
***
## New Dialogue Tree Module
#### Branching Dialogue
See https://github.com/uchicago-cs/chiventure/issues/446
#### Implementation
From a coding perspective, dialogue trees are relatively simple to implement using functions (see https://github.com/uchicago-cs/chiventure/pull/470). This leads to the easy conclusion that a dialogue tree struct can consist of function pointers, and that the module can include functions to print text in different colors. However, the idea of functions and function pointers is complicated by the need to integrate WDL/WDL++ specification. We will have to work closely with the WDL/WDL++ team to coordinate what is possible/doable on their end as well as ours.
***
## Integration of NPC Module
#### game-state
npc.c and npc.h would take the form of game-state modules listed above.
#### WDL/WDL++
Specifying an NPC should not be too difficult, as the struct is essentially a mix of components of items and players. The only issue I foresee is dialogue trees. As mentioned above, it is relatively simple to code dialogue trees using functions that print different text then call another function based on user input. It will be more of a challenge to program a framework for WDL/WDL++ specification of dialogue trees.
***
## RPG-Battle Ideas
#### ideas provided by the rpg-battle team including Sophie Veys and Celia Anderson
- Hostile NPCs that can engage in battle
- Weapons and spells that NPCs can have and use
- NPC battle related stats
  - XP
  - HP/damage
  - HP regenerating (heal)
- Players should battle NPCs with similar battle stats
- NPC death
- NPC item drop post death