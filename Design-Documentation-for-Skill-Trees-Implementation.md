This page is a work in progress, and will eventually be the design document that will provide guidance during implementation. It will specify the data structures and functions provided and required by the skill trees module. 

<details>
<summary>Initial Ideas</summary>
Most likely will be made from directed graphs
Either that or two lists inside of a skill struct: list of prerequisite skills for this skill, and a list of skills unlocked after this skill. 

Different types of structs that we’ll have:
Global directed graph that, once the game is created, does not change
This is edited when the game maker is specifically working with skills.
Individual, player-based skill-list that can have skills pushed and possibly popped in/out
This is edited when the game maker is designing the world and wishes to implement skill trees into that world. 

//a skill is: active or passive - layer uses it, or its a tiny blob that affects player stats
//all skills have description
//if active, the skill has an effect on usage, whether in the battle system or in the open world.
//if passive, it can affects player stats


List of player’s active skills, unique to each character:
Players_active_skills[20] (where 20 is the max number of active skills obtainable)
List of player’s passive skills, unique to each character:
Players_passive_skills[20] (where 20 is the max number of passive skills obtainable)

Functions needed in regards to this:
	1) Push a skill into one list
	2) Pop a skill from one list
	3) Create these lists — used when the game is created
	4) Free these lists — used when a game is deleted
	5) Activate passive skills — Activates all passive skills in the list
	6) Has skill — Returns true or false, based on whether the skill is unlocked or not.


Player’s skill, unique to each character:
Struct {
	//Skill name // Name of the skill
	//Current level // level of the skill - You can level up skills
	//Current experience // Percentage out of 100% to how close the player is to leveling up
	//String description // Description of the skill
	//Function ability // Either a string to be parsed or a function pointer.
	
} player_skill

Functions needed in regards to this:
	1) Call skill — Activates the ability inside of the skill, whether passive or active.
		I.e., if passive, it’s called right when the level/world is created, and never ends.
	2) Increase a skill’s experience
	3) Increase a skill’s level
	

Overall skill tree, shared by every player:
Struct {
	//Skill name // Name of the skill
	//Dependencies // Which skills are required to unlock this skill
	//Skills unlocked after// Skills that have this struct’s skill as a dependencies. 
	//Max level // Max level that this skill can be. 

} skill_tree

Functions needed in regards to this:
	1) find_requirements — A player calls this when they want to know how to get a skill.
	2) find_unlockables — A player calls this when they want to know what they can get after they unlock this skill.

Functions that we need: 
get_skill(char* skill_name):
Returns a skill struct.
create_skill(char* skill_name):
Returns a skill struct after mallocing it.
free_skill(skill_struct* skill_name):
 Frees a skill struct.
</details>

<details><summary>Player Stats Interactions</summary>
Player stats will allow us to link to the Exp gain functions in their work in order to implement a level-up system inside of playerstats, if we wanted to. Additionally, cooldown systems/how much damage a skill does is not something that playerstats will be working on but instead will be something that battle systems might be working on, so that is something we still need to figure out. 
</details>

# Design Document for Skill Trees
###### Version 1.0

Our design is based around two main objects:

* A static, global skill tree
* Dynamic, individual skill trees for each character

The goal of this dual-object approach is to front-load most of 
the heavy work at the launch of the game to minimize the work 
required to interact with skills later on. This approach will 
also provide a very clear interface for potential integration 
with other features. 

Below we will describe further how these two objects will be 
structured, as well as provide documentation for interfacing. 

<details>
<summary>Global Skill Tree Implementation</summary>

The global skill tree will serve as a master-list of all of 
the skills available to the player. It will be loaded into 
memory at the launch of every play-through, and will not be 
changed much later on through the play-through. 

The implementation will look something like as follows
```C
    typedef struct g_skill_node{
        const char *name;
        const char *description;
        int id;
        int *dependencies;
        int max_level;
        void *effect; 
        # potential future fields
    } g_skill_node_t;

    typedef struct g_skill_tree{
        int size;
        g_skill_node_t* skills[];
    } g_skill_tree_t;
```
Each skill will have a node that stores all of the relevant information,
and the tree will hold all of these nodes together. One key feature of 
this design is that each skill will have an integer ID attached to it. 
This will greatly reduce the friction with interactions between multiple
skill nodes in the future. Another key feature here is that the tree is 
not actually a tree, nor a graph, but rather just a table, mapping ID 
values to the nodes associated with them. This will greatly simplify the 
individual skill trees for the players later on. 

One benefit of this implementation is that in the future, should there 
be a need to add more data fields to skills, it can be done by just 
adding fields to the node struct, without having to change much 
preexisting code. 

One detail that is still unclear is how we will store the effects of the
skills. This part will be updated later on when the interactions with 
other features becomes more clear. 
</details>

<details>
<summary>Global Skill Tree Interface</summary>

At startup, the game will initialize the global skill tree. This will
be done via an init function. 
```C
    g_skill_tree_t *init_g_skill_tree(int size, const char *names, 
        const char *descriptions, int **dependencies, int *max_levels,
        void **effects);
```
This function will take in some parsed parameters from WDL to 
initialize a skill tree containing all of the skills. 

This function will use some internal helper functions to initialize
each individual node. These include
```C
    g_skill_node_t *init_g_skill_node(const char *name, const char *description
        int id, int *dependencies, int max_level, void *effect);
```
To free the tree when the game is closed, there will be some free function:
```C
    int free_g_skill_tree(g_skill_tree_t *tree);
```
which will call the corresponding internal helper function:
```C
    int free_g_skill_node(g_skill_node_t *node);
```
Interactions with the global skill tree will be (mostly) read-only. 
Therefore, interfacing will be done with the following functions:
```C
    const char *get_skill_name(g_skill_tree_t *tree, int id);
    const char *get_skill_description(g_skill_tree_t *tree, int id);
    int **get_skill_dependencies(g_skill_tree_t *tree, int id);
    int *get_skill_max_level(g_skill_tree_t *tree, int id);
    void *get_skill_effect(g_skill_tree_t *tree, int id);
```
All of these accessing functions will be reliant on the ID values
associated with the skill. Alternatively, there will also be a set 
of functions that can take in the skill name instead of the ID:
```C
    int get_skill_id_n(g_skill_tree_t  *tree, const char *name);
    const char *get_skill_description_n(g_skill_tree_t *tree, const char *name);
    int **get_skill_dependencies_n(g_skill_tree_t *tree, const char *name);
    int *get_skill_max_level_n(g_skill_tree_t *tree, const char *name);
    void *get_skill_effect_n(g_skill_tree_t *tree, const char *name);
```
These functions should be the only way that other features or the
user interacts with the global skill tree. 
</details>

<details>
<summary>Individual Skill Tree Implementation</summary>

Because this design front-loads the work of setting up the skill tree,
each individual skill tree will have a much simpler implementation.
```C
    typedef struct i_skill_tree{
        int size;
        int *skills;
    } i_skill_tree_t;
```
Each player instance will contain one of these structs, which contains
only a table that maps each skill ID to its level. The benefit of having 
this implementation is that it saves space in storing player data, and 
avoids cluttering with having too many skill struct nodes. 
</details>

<details>
<summary>Individual Skill Tree Interface</summary>
Individual skill trees will be initialized and freed with the 
following functions:

```C
    i_skill_tree_t *init_i_skill_tree(int size, int *skills);
    int free_i_skill_tree(i_skill_tree_t *tree);
```
The initialization will involve passing in starting values for the 
skill level of all of the skills. 

Interactions with individual skill trees will be done through 
the following functions:

```C
    int get_skill_level(i_skill_tree_t *tree, int id);
    int get_skill_level_n(i_skill_tree_t *tree, const char *name);
    bool can_level_skill(i_skill_tree_t *tree, int id, int level);
    bool can_level_skill_n(i_skill_tree_t *tree, const char *name, int level);
    int level_skill(i_skill_tree_t *tree, int id, int level);
    int level_skill_n(i_skill_tree_t *tree, const char *name, int level);
```
Because the individual skill tree is very minimal, interactions will
involve more with interfacing with the global skill tree. 
</details>
