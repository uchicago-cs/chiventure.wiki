# Overview


# New Structs
```C
typedef enum {
    POSITIVE,
    NEGATIVE,
    NEUTRAL;
} tone_t;
```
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


# HOSTILE NPC Provoking Player