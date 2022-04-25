Currently, the achievements that must be completed to complete a quest are in a linked list structure. With a linked list, all achievements must be complete in order to complete the quest. However, we would like to add the ability to create multiple path ways within a quest - a common RPG element. To accomplish this we wish to implement a tree data-type struct as this would best facilitate the multiple paths of achievements a player could take in order to complete a quest.

New Structure:
Currently there exists an achievement linked list structure as follows:


```C
typedef struct achievement_llist {
    achievement_t *achievement;
    struct achievement_llist *next;
} achievement_llist_t;
```

We would like to alter this to something similar to the following:

```C
typedef struct achievement_tree{
    achievement_t *achievement;
    struct achievement_tree *parent;
    struct achievement_tree  *rsibling;
    struct achievement_tree *lmostchild;
} achievement_tree_t;
```

This doubly-linked tree will allow us to progress down the tree to reach further achievements, climb back up the tree to reach other quest paths, and traverse across the tree to take different paths within a subquest. We plan on having the player stay on the same branch they chose and not being able to go back or change their path. We also want the player to complete the achievements in order. In the future, we may also write code to allow the game author to show the full paths in order to show their players all options. We might want to talk to the graphics team after we implement trees to discuss this possible feature.

This would result in the revision of the quest struct from:

```C
typedef struct quest{
    UT_hash_handle hh;
    long int quest_id;
    achievement_llist_t *achievement_list;
    item_t *reward;
    int status;  
} quest_t;
```

to 
```C
typedef struct quest  {
    UT_hash_handle hh;
    long int quest_id;
    achievement_tree_t *achievement_tree;
    item_t *reward;
    int status;  
} quest_t; 
```

This change in structure will require the restructuring of existing code to accommodate the tree structure particularly in the initialization functions.  Furthermore, we will also need to create new functions which implement different types of searches (breadth, depth, etc.) to meet the requirements of the add_achievement_to_quest as well as the status functions. A new function will be needed to check if the quest is completed, as the previous linked list implementation where it would be checked if every achievement was completed will no longer apply. The new tree implementation would allow the quest to be finished only if a branch were completed and would not necessarily require every possible achievement to be finished. We still need to discuss how we will incorporate the original code or if the new code allows for a "linked list" quest to be satisfied as well as the new tree structure.

## Simple Visualization + Pros and Cons:

```
Quest
 |
 p1 ----- p2 ------ p3 ---- p4  
 |        |         |       |
 p1       p2        p3      p4
          |                 |
          p2a - p2b         p4
```
[Source](https://stackoverflow.com/questions/16877427/how-to-implement-a-non-binary-tree)

As shown in the visualization, this data structure allows quests to branch into multiple different paths at any point. This is a huge improvement over the original linked list structure which only allowed a single path. Still, depending on the operations supported by this data structure, it may not be the most efficient solution. Once it is initialized, the size of a quest tree will remain constant, since quests generally don't change once they are given to the player (even if the ability to add more achievements to a quest after assignment to the player is added, there is never a situation where the previously assigned quests will change and where the horizontal linked list in the diagram will change size after initialization). Becuase of this, the extra capability of being able to add items to the quest tree due to the linked aspect of this data structure isn't useful, and is not worth the potential performance cost of search functions in linked data structures. Since Chiventure is a text-based adventure game engine and not an engine for a real-time game where framerate would make a massive impact, minor performance issues like this aren't the end of the world, so replacing this structure shouldn't be a priority. Still, it should be kept in mind for future improvements.