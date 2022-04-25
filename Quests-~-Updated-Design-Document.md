This page specifies the structures and functionality of the quests module.
## Version 2.0
As of spring 2021, quest functionality has changed significantly since the original design. Quests utilize a doubly-linked non-binary tree of achievements to allow for multiple pathways of completion. 
<details> 
<summary>Missions</summary>
Missions are distinguished between passive and active. A passive mission is one that the player doesn't actively pick up from an NPC, or other sources. An active mission is one that the player actively searches for in the chiventure landscape. Previously, a quest was only to visit an NPC or collect an item, but we wanted to branch out more and offer more quest opportunities, like visiting a room or killing an NPC (maybe a dragon!). Both types of missions are included in the union type.

``` C
typedef struct passive_mission{
    int xp;
    int levels;
    int health;
} passive_mission_t;

typedef struct active_mission {
    item_t *item_to_collect;
    npc_t *npc_to_meet;
    npc_t *npc_to_kill;
    room_t *room_to_visit;
} active_mission_t;

typedef union mission {
    active_mission_t *a_mission;
    passive_mission_t *p_mission;
} mission_t;
```
</details>