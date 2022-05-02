# Overview
This document will cover how NPCs can be integrated with battle modules. While the Battles team is responsible for the [design of the battle](https://github.com/uchicago-cs/chiventure/wiki/Battles-~-Design-Document), the NPC-Battle Integration team will make certain design choices for what types of NPCs can engage in battle and in what setting. The following document basically covers:
* npc_battle module
***

* Class type
    * Skill Trees Integration
* Open World Integration

## Relevant Modules
> battle_structs.h
> battle_common.h
> battle_ai.h
> npc.h
> npc_battle.h
> npc_move.h

# npc_battle
Comparing the structs in the NPC and battle modules respectively, we’re interested in including class_type and battle_item_t *items into the npc_battle_t in order to increase compatibility with combatant_t in the battle_structs module. In terms of compatibility issues between npc and battle structs, we find none, but we see the potential for improvement in the stat_changes_t struct to implement the temporary stat change feature. For example, stat_changes_t could be incorporated into stat_t such that the temp_stat struct contains temporary stats implemented only during battle. However, this implementation is highly dependent on the battles team’s design choices.

Some changes can be made to the npc_t and npc_battle_t struct:
1. Incorporating class_t and item_hash_t *inventory into the npc_battle_t struct
2. What NPC classes can engage in battle?
3. Have a separate battle_items_t *items struct in npc_battle_t?
4. Instead of bool will_fight, incorporate hostility_t struct into npc_t?

# 
Class development with skill_trees for each class type in mind