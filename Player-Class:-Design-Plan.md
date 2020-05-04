# Design
## Key Features
* Provide basic classes for game developers to utilize
* Provide framework for game developers to create their own classes in place of or in addition to our provided classes
* Work with rpg-battle team to implement specific combat statistics / effects for different classes
* Work with other teams to implement additional game functionality based on class, such as custom dialogue, custom NPC names, custom item usage, etc.
## Data Structures
* class_t struct
  * char* Name
  * char* Description
  * attribute** Array of attributes
  * stats_t* Base Stats 
  * Array of actions
  * combat_action_t** Combat
  * game_action** Non-combat
## Modules
### Playerclass 
* Create a new playerclass
  * class_t* = class_new(char* name, char* desc, stats_t* stat, combat_action_t** combat, game_action** custom);
* Set values inside the playerclass
  * int class_setname(class_t* c, char* name);
  * int class_setdesc(class_t* c, char* desc);
  * int class_setattributes(class_t*, attribute** attributes);
  * int class_setstat(class_t* c, stat_t* stat);
  * int class_setcombat(class_t* c, combat_action_t** combat);
  * int class_setcustom_actions(class_t* c, game_action** custom);
* Get values inside the playerclass
  * char* class_getname(class_t* c);
  * char* class_getdesc(class_t* c);
  * attributes** class_getattributes(class_t* c);
  * stat_t* class_getstat(class_t* c);
  * combat_action_t** class_getcombat(class_t* c);
  * game_action** class_getcustom_action(class_t* c);
* Free a playerclass
  * void class_free(class_t* c);
