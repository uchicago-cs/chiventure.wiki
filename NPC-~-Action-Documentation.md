# Introduction
Action is an aspect of the NPC module which allows the player to interact with the NPCs by talking to and trading with them. The current actions can be split into three larger groups, called KIND 4, KIND 5, and KIND 6 ACTIONS. The name of these groups is inspired by, but not directly related to, actions KIND 1, 2, 3, in the action management code. With KIND 4 ACTIONS, the player can either ignore or talk to the NPCs. In KIND 5, the player can give or steal an item from the NPCs. In KIND 6, the player can TRADE or BUY with the NPCs. Furthermore, KIND 4 ACTIONS only include an interaction between the player and NPC, KIND 5 has the player, NPC, and one item, and KIND 6 has the player, NPC, and two items. 

# Structure
The six current actions we have are represented in an enum called npc_actions. 

    enum npc_actions {
        // KIND 4 ACTIONS
        TALK_TO,
        IGNORE,
        // ATTACK,
    
        // KIND 5 ACTIONS
        GIVE,
        TAKE,

        // KIND 6 ACTIONS
        TRADE,
        BUY,
        SELL
    };


The main structure of Actions is a linked list of npc_action which is as followed.

    typedef struct npc_action {
    char *c_name; // e.g. "ignore" 
    enum npc_action_kind kind; 
    } npc_action_t;

# Implementation
The three basic functions of `npc_action_new`, `npc_action_init`, and `npc_action_free` act as the foundations for all of the other higher level functions. They perform the actions of allocating a new linked list on the heap, initializing an already existing linked list, and freeing the pointer to the linked list respectively. 

Another important function is `get_npc_actions` which simply returns a linked list of all supported NPC actions. This function will be used for when it is necessary to retrieve how the player can interact with the NPC, for example when determining what kinds of dialogues to show. 

With these foundations in mind, the higher level functions of this module consist of `do_npc_action`, `do_npc_item_action`, and `do_npc_item_item_action`. They all share the same basic parameters of context struct encapsulating the shared state in chiventure, an NPC action type struct, an npc struct, and a string describing the result of the function. The first few include structures from other modules and can be found in the respective modules. The last parameter of the string is especially useful for integrating the npc actions aspect with the npc dialogue aspect, which is explained more in depth in the action in the [NPC Dialogue and Action Implementation](https://github.com/uchicago-cs/chiventure/wiki/NPC-Dialogue-and-Action-Implementation) documentation. The `do_npc_item_action` and `do_npc_item_item_action` follow the same basic parameters except the former has one extra slot for an item and the latter has two extra slots for items. If all conditions are met, the player is able to successfully interact with the npc and a success string as an out parameter. 