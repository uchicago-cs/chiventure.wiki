Discussion of Current Structure:
Currently, the achievements that must be completed to complete a quest are in a linked list structure. With a linked list, all achievements must be complete in order to complete the quest. However, we would like to add the ability to create multiple path ways within a quest - a common RPG element. To accomplish this we wish to implement a tree data-type struct as this would best facilitate the multiple paths of achievements a player could take in order to complete a quest.

New Structure:
Currently there exists an achievement linked list structure as follows:

`typedef struct achievement_llist{

}`

`typedef struct achievement_llist {
    achievement_t *achievement;
    struct achievement_llist *next;
} achievement_llist_t;`

We would like to alter this to something similar to the following:

`typedef struct achievement_tree{`
    `achievement_t *achievement;`
    `struct achievement_tree *parent;`
    `struct_achievement_tree  *rsibling;`
    `struct_achievement_tree *lmostchild;`
`}achievement_tree_t;`

This doubly-linked tree will allow us to progress down the tree to reach further achievements, climb back up the tree to reach other quest paths, and traverse across the tree to take different paths within a subquest.


Revision to Existing Functions: