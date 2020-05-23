#### team-npc: Lily Ehsani, Sadrac Camacho Guitierrez, Keith Heinz, Val Muhalia, Alex Sun


## Introduction
This document will outline the design of player interaction with NPCs. This will intersect with action management, UI, and CLI.

## Important Existing Interfaces
#### action_structs.h

This file includes an enum outlining the current actions that are doable for the player (which the CLI can parse). These actions are split into three "kinds." We propose three new kinds to handle actions involving NPCs:
- KIND 4 ACTIONS - ACTION <npc\>
    - This kind will include actions such as TALK, BATTLE, IGNORE, etc. that involve only the player and the NPC.
- KIND 5 ACTIONS <npc_item>
    - This kind will include actions such as GIVE and TAKE that involve the player, the NPC, and one item.
- KIND 6 ACTIONS - ACTION <npc_item_item>
    - This kind will include actions such as TRADE and BUY that involve the player, the NPC, and two items.
    - It is possible that this kind will simply involve two calls to actions in kind 5.

It is important to note that these functions will likely not involve much of the existing action management code, as they will have to interact with the new NPC struct. For this reason, we plan to create an npc_action module within the current NPC folders. **They are named kinds 4, 5, and 6 just to avoid confusion with the existing kinds.**

## New npc_action module
#### npc_action_structs.h
If we base this struct on the current action_type_t struct and its supporting enums, it will look something like this:

``` C
enum npc_actions {
    // KIND 4 ACTIONS
    TALK_TO,
    IGNORE,
    // ATTACK,
    
    // KIND 5 ACTIONS
    GIVE,
    STEAL,

    // KIND 6 ACTIONS
    TRADE,
    BUY
};

enum npc_action_kind {
    NPC = 4,
    NPC_ITEM = 5,
    NPC_ITEM_ITEM = 6
};

typedef struct npc_action_type {
    char *c_name; // e.g. "ignore"
    enum npc_action_kind kind;
} npc_action_type_t;
```
Keeping the same structure as the existing action management code is good for continuity and reflects our method with the game-state npc files.

#### npc_actionmanagement.h
- New, init, and free functions for npc_action_type_t structs.
- A function that creates a linked list of support npc actions.
- Functions that execute each kind of npc action.

