# Introduction
This documentation outlines the integration of rpg-specific npc functionalities into the current Chiventure framework. Additionally, we will outline overlaps and intrinsic dependencies between our team and other related teams specifically the rpg-battle team, the other npc-specific team, and potentially other teams depending on what rpg-features we hope to integrate.

# Familiarization with Chiventure modules and opportunities for rpg-npc implementation
### npc battle feature
Aspects such as npc battle features would work closely with the wdl module to integrate the possibility of a battle object. Moreover the actions module would need to be built upon to include battle actions. We may also integrate the possibility of saving and loading the current game state within a fight which would require work with the game_state module.

# Team Dependencies
## NPC Team
One aspect we are naturally relying upon is the struct that the NPC team would create is a npc module wherein there is an npc struct containing the general characteristics of each npc.