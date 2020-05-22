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
* Player stats, such as health, experience, speed, attack, mana, stamina, charisma, etc. 
  * Handled by team RPG player stats
* Skill trees (unlock spells like teleportation, lock-picking, or magic light sources for some random underwater room that would put a normal torch out) 
  * Handled by team RPG skill trees
* Player statuses: these would be effects that modify a player's stats for a given amount of time or until a condition is fulfilled 
  * Handled by team RPG player stats

***
### Player Class
This could be implemented as a struct in player.h that includes fields such as:
* Class name
* Base stats (stat struct, described later)
* List of skills

***

### Player Race
As of right now, it seems like a player's race will have no effects on stats/skills/etc. Therefore, it can simply be an additional string field in the player struct.

***

### Player Stats
In the `rpg-stats` branch in the file `include/game-state/stats.h`:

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
This could be included in the class struct.

***

### Player Statuses
Status could be implemented as a struct in game_action.h. This struct could include fields such as:
* Name of status
* List of effects
* List of conditions that have to be met before removing status
A list of status structs could then be added to the player struct.

***

### Summary of Ideas
Note that these are rough ideas, and some of the more pseudocode-y ideas are written as comments to be fleshed out more later.

In player.h:
```C
typedef struct class {
    char *name;
    stats_hast_t *base_stats;
    // skill tree from rpg skilltree team
} class_t;

typedef struct stats {
    /* hh is used for hashtable, as provided in uthash.h*/
    UT_hash_handle hh;
    char *name;
    int value;
} stats_t;

typedef struct stats stats_hash_t;

/* A player in game */
typedef struct player {
    /* hh is used for hashtable, as provided in uthash.h*/
    UT_hash_handle hh;
    char *player_id;
    class_t *class;
    char *race;
    stats_hast_t *stats;
    // list of statuses
    item_hash_t *inventory;
} player_t;
```
And in game_action.h:
``` C
typedef struct status {
    char *name;
    // effects list
    // conditions list
} status_t;
```