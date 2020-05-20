#### team-npc: Lily Ehsani, Sadrac Camacho Guitierrez, Keith Heinz, Val Muhalia, Alex Sun


## Introduction
This document will outline the design of player interaction with NPCs. This will intersect with action management, UI, and CLI.

## Important Existing Interfaces
#### action_structs.h

This file includes an enum outlining the current actions that are doable for the player (which the CLI can parse). These actions are split into three "kinds." We propose three new kinds to handle actions involving NPCs:
- KIND 4 ACTIONS - ACTION <npc\>
    - This kind will include actions such as TALK, BATTLE, IGNORE, etc. that involve only the player and the NPC.
- KIND 5 ACTIONS - ACTION <npc_item>
    - This kind will include actions such as GIVE and TAKE that involve the player, the NPC, and one item.
- KIND 6 ACTIONS - ACTION <npc_item_item>
    - This kind will include actions such as TRADE and BUY that involve the player, the NPC, and two items.
    - It is possible that this kind will simply involve two calls to actions in kind 5.

It is important to note that these functions will likely not involve much of the existing action management code, as they will have to interact with the new NPC struct. For this reason, an argument can be made that npc_actions should exist in its own right. This will be discussed.