This wiki page is devoted to documenting how the player stats team designs and implements the stats and effects struct. *** Note that it's still a work in progress and will be updated once there are new changes. 


###### Version 1.0


<details>
<summary>Player Stats Implementation</summary>


The implementation is as follows
```C
typedef struct stats {
    stats_global_t *global;
    double val;
    double max;
    double modifier; 
    UT_hash_handle hh; 
} stats_t;

typedef struct stats stats_hash_t;
```
***
Note that the stats_global_t is a struct covered in version 1.1, where the pointer points to the global list of stats that will be available in the game. 
</details>

<details>
<summary>Player effects Implementation</summary>


The implementation is as follows
```C
typedef struct effects{
    char *name; 
    bool status;
    stat_mod_t *stat_list;
    UT_hash_handle hh; 
} stat_effect_t;

typedef struct effects effects_hash_t;
```
</details>

<details>
<summary> Linking an effect to multiple stats</summary>

The implementation is as follows
```C
typedef struct stat_mod {
    stats_t *stat;
    double modifier;
    int duration;
    struct stat_mod *next;
} stat_mod_t;
```

</details>



###### Version 1.1
After meeting with Borja, we want to introduce the global stats and effects struct, which ensures the devs will be able to specify the possible stats and effects with the maximal value they could have in the game. The struct has not been finalized but it's partially implemented.

<details>
<summary> The Global stats</summary>

The implementation is as follows
```C
typedef struct stats_global{
    char *name;
    double max;
    UT_hash_handle hh; 
} stat_global_t;

typedef struct stats_global stats_global_hash_t;
```
</details>