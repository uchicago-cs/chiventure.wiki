#### team-npc: Lily Ehsani, Sadrac Camacho Guitierrez, Keith Heinz, Val Muhalia, Alex Sun


## Introduction
This document will outline the design of player interaction with NPCs. This will intersect with action management, UI, and CLI.

## Important Existing Interfaces
#### action_structs.h

This file includes an enum outlining the current actions that are doable for the player (which the CLI can parse). These actions are split into three "kinds." We propose three new types to handle actions involving NPCs:
- TYPE 1 ACTIONS - ACTION <npc\>
    - This kind will include actions such as TALK, BATTLE, IGNORE, etc. that involve only the player and the NPC.
- TYPE 2 ACTIONS - ACTION <npc_item>
    - This kind will include actions such as GIVE and TAKE that involve the player, the NPC, and one item.
- TYPE 3 ACTIONS - ACTION <npc_item_item>
    - This kind will include actions such as TRADE and BUY that involve the player, the NPC, and two items.
    - It is possible that this kind will simply involve two calls to actions in kind 5.

It is important to note that these functions will likely not involve much of the existing action management code, as they will have to interact with the new NPC struct. For this reason, we plan to create an npc_action module within the current NPC folders.

## New npc_action module
#### npc_action struct
This struct will be based on the current action_