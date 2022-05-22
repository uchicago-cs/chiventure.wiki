# Overview


# New Structs
```C
typedef enum {
    POSITIVE,
    NEGATIVE,
    NEUTRAL;
} tone_t;
```
Note: we added tone_t to the node struct so that NPC dialogue options can be coded by tone as well, facilitating the 2nd case of the two listed below (NPC provokes player)
```C
typedef struct node {
    tone_t tone;
    char *node_id;
    char *npc_dialogue;
    int num_edges;
    int num_available_edges;
    edge_list_t *edges;
    node_action_t *actions;
} node_t;
```
```C
typedef struct edge {
    tone_t tone;
    char *quip;
    node_t *from, *to;
    condition_t *conditions;
} edge_t;
```

# New Functions
```C
void convert_hostility(npc_t *npc, node_action_t *actions)
{
    assert(npc != NULL);
    assert(actions != NULL);

    if (actions->action == START_BATTLE && 
        npc->hostility_level == CONDITIONAL_FRIENDLY) {
        npc->hostility_level = HOSTILE;
    }
    return;
}
```

# Player Provoking CONDITIONAL_FRIENDLY NPC
In this case, a FRIENDLY NPC is provoked through NEGATIVE-tone player dialogue and turned HOSTILE. A HOSTILE NPC will immediately initiate a battle.


# HOSTILE NPC Provoking Player
In this case, the NPC will say a NEGATIVE-tone dialogue, which will trigger the player to automatically battling.