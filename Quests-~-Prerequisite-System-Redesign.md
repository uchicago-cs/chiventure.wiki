# Overview

The current quest prerequisite system is extremely limiting. Right now, quest prerequisites only consist of stat requirements (health and level requirements) that are stored in the `stat_req_t` struct. We intend to change this system into a fully-fledged prerequisite system that also allows tasks and quests to be pre-requisites of other quests, which is a key feature in RPG games. Additionally, we intend to expand this system's use-cases. Right now, the stat requirement system isn't fully integrated into the Quest module. Even though all of the functions for initializing and checking stat requirements exist, they are never called. This redesign will involve reworking these checks to work with the new quest and task prerequisites and then implementing these checks into the quest completion checks (more info below). Lastly, this redesign will also expand the prerequisite system to work for achievements in addition to quests. By allowing achievements to have other achievements and quests as prerequisites separate from the overall quest tree, complex quest structures, such as quests involving non-linear achievements, become possible. 

# Structure Changes
## Old Structures
Right now, the prerequisite system consists of the following `stat_req` struct:
```
typedef struct stat_req {
    int hp;
    int level;
} stat_req_t
```
Where `stat_req_t` objects are then stored in the `quest` struct and not in the `task` struct:
```
typedef struct quest  {
    UT_hash_handle hh;
    long int quest_id;
    achievement_tree_t *achievement_tree;
    reward_t *reward;
    stat_req_t *stat_req;
    int status;  
} quest_t;

typedef struct task {
    mission_t *mission;
    long int *id;
    bool completed;
} task_t;
```
## New Structures
First, we want to replace the `stat_req` struct with the following more general `prereq` struct that supports our new features
```
typedef struct prereq {
    int hp;
    int level;
    id_list_t *task_list;
    id_list_t *quest_list;
} prereq_t
```
Note the use of a new `id_list_t` type, which is a reference to a new linked-list struct of `long` ids, the current format for quest and task ids that are used for searching in other places in the quest module. The `id_list` struct should be defined as below:
```
typedef struct id_list {
    id_list_node_t *next;
    int length;
} id_list_t

typedef struct id_list_node {
    long int id;
    id_list_node_t *next;
} id_list_node_t
```
Additionally, references to this new `prereq` struct should be added to the `quest` and `task` structs. The revised structs should look as follows:
```
typedef struct quest  {
    UT_hash_handle hh;
    long int quest_id;
    achievement_tree_t *achievement_tree;
    reward_t *reward;
    prereq_t *prereq;
    int status;  
} quest_t;

typedef struct task {
    mission_t *mission;
    long int *id;
    prereq_t *prereq;
    bool completed; 
} task_t;

```