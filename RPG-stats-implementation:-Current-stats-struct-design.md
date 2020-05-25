This wiki page is devoted to documenting how the player stats team designs and implements the stats and effects struct. ***Note that it's still a work in progress and will be updated once there are new changes. 


###### Version 1.0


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




###### Version 1.1
After meeting with Borja, we want to introduce the global stats and effects struct. This way we can specify the structs and 