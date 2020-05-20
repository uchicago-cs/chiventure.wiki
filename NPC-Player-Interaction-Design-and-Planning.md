#### team-npc: Lily Ehsani, Sadrac Camacho Guitierrez, Keith Heinz, Val Muhalia, Alex Sun


## Introduction
This document will outline the design of player interaction with NPCs. This will intersect with action management, UI, and CLI.

## Important Existing Interfaces
#### action_structs.h

This file includes an enum outlining the current actions that are doable for the player (which the CLI can parse). These actions are split into three "kinds." We propose three new kinds to handle actions involving NPCs:
- KIND 4 ACTIONS - ACTION <npc>
    - This kind will include actions such as 