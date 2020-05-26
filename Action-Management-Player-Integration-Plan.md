### Introduction
The player module in game state currently defines a player as follows:

```C
/* A player in game */
typedef struct player {
    /* hh is used for hashtable, as provided in uthash.h*/
    UT_hash_handle hh;
    char *player_id;
    int level;
    int health;
    int xp;
    item_hash_t *inventory;
} player_t;
```
The RPG team wants the following features (copied from [here](https://github.com/uchicago-cs/chiventure/wiki/%22Player%22-Implementation:-Current-Support-&-Integration-with-WDL)):
* Player class (monk, knight, healer, ninja, etc.) with different skills/stats 
  * Handled by team RPG player class
* Player race (human, orc, elf, etc.)
  * Handled by ?
* Player stats, such as health, experience, speed, attack, mana, stamina, charisma, etc. 
  * Handled by team RPG player stats
* Skill trees (unlock spells like teleportation, lock-picking, or magic light sources for some random underwater room that would put a normal torch out) 
  * Handled by team RPG skill trees
* Player statuses: these would be effects that modify a player's stats for a given amount of time or until a condition is fulfilled 
  * Handled by team RPG player stats

***
### Player Class
In the `dev` branch in the file `include/playerclass/class_structs.h` ([link](https://github.com/uchicago-cs/chiventure/blob/dev/include/playerclass/class_structs.h)):
``` C
/* A player class struct storing the name, descriptions, attributes, 
 * and stats */
typedef struct class {
    // Name of the class
    char* name;

    // A short description of the class
    char* shortdesc;

    // A long description of the class
    char* longdesc;

    // An object containing all the attributes of the class
    obj_t* attributes;

    // All the stats of the class
    stats_t* stats;

    // Class skilltree
    skilltree_t* skilltree;

    // Class combat actions
    skill_t* combat;

    // Class noncombat actions
    skill_t* noncombat;

} class_t;
```

The only addition necessary to the player struct would be a `class_t` field.
***

### Player Race
As of right now, it seems like a player's race will have no effects on stats/skills/etc. Therefore, it can simply be an additional string field in the player struct.

***

### Player Stats
In the `rpg-stats` branch in the file `include/game-state/stats.h` ([link](https://github.com/uchicago-cs/chiventure/blob/rpg-stats/include/game-state/stats.h)):

``` C
/* This struct represents a stat of the player.
 * It contains:
 *      the name of the stat, 
 *      which is also the key to the hashtable
 *
 *      the base value of the stat, 
 *      whose final value will be multiplied by the modifier
 * 
 *      the max value of the stat
 * 
 *      cumulative modifiers from effects, set to 1 by default
 * */
typedef struct stats {
    char *name;
    double val;
    double max;
    double modifier; 
    UT_hash_handle hh; 
} stats_t;

typedef struct stats stats_hash_t;
```
In this same branch, the RPG player stats team has already placed a `stats_hash_t` field inside the `player_t` struct.
***

### Player Skill Trees
In the `skilltrees/skill_tree` branch in the file `include/skilltrees/stdst.h` ([link](https://github.com/uchicago-cs/chiventure/blob/skilltrees/skill_tree/include/skilltrees/stdst.h)):
``` C
/* An INDIVIDUAL skill, belonging to a player */
typedef struct skill {
    // The skill ID that uniquely identifies the skill
    sid_t sid;

    // The skill type
    skill_type_t type;

    // The name of the skill
    char* name;

    // The description of the skill
    char* desc;

    // The player's current level of the skill
    unsigned int level;

    // The player's current experience points associated with the skill
    unsigned int xp;

    // The pointer to the function that will execute the skill effect
    skill_effect_t effect;

} skill_t;

/* ALL the skills belonging to a player */
typedef struct inventory {
    // An array of active skills belonging to a player
    skill_t** active;

    // The number of active skills belonging to a player
    unsigned int nactive;

    // The maximum number of active skills a player can possess
    // (This field helps to enforce skill tree balancing)
    unsigned int max_active;

    // An array of passive skills belonging to a player
    skill_t** passive;

    // The number of passive skills belonging to a player
    unsigned int npassive;

    // The maximum number of passive skills a player can possess
    // (This field helps to enforce skill tree balancing)
    unsigned int max_passive;

} inventory_t;
```

The only addition necessary to the player struct would be an `inventory_t` field.

***

### Player Statuses
In the `rpg-stats` branch in the file `include/game-state/stats.h` ([link](https://github.com/uchicago-cs/chiventure/blob/rpg-stats/include/game-state/stats.h)):
``` C
 /* This struct represents an effect that changes player's stats.
  * It contains:
  *      the name of the effect,
  *      which is also the key to the hashtable
  *
  *      a bool checking if the effect is activated
  *
  *      the duration of the effect
  * 
  *      a linked list, stat_mod, which contains the stats effected
  *      and the modifier value for each stat
  * */
typedef struct effects{
    char *name; 
    bool status;
    stat_mod_t *stat_list;
    UT_hash_handle hh; 
} stat_effect_t;

typedef struct effects effects_hash_t;
```
In this same branch, the RPG player stats team has already placed an `effects_hash_t` field inside the `player_t` struct.
***

### Summary of Ideas
Based on the structs built by the RPG teams, the player struct will end up looking something like this:
```C
/* A player in game */
typedef struct player {
    /* hh is used for hashtable, as provided in uthash.h*/
    UT_hash_handle hh;
    char *player_id;
    int level;
    int health;
    int xp;
    class_t *player_class;
    char *player_race;
    stats_hash_t *player_stats;
    effects_hash_t *player_effects;
    inventory_t *player_skills;
    item_hash_t *inventory;
} player_t;
```
Note that I have sent a message to the skill trees team involving the ambiguous naming of the inventory_t struct; this may have to be updated soon