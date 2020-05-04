#`` NPC Design and Planning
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

dialogue tree struct should include:
- 
***
## Integration of NPC Module
In progress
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