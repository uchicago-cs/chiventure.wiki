

`typedef enum move_type {`

     int speed; //The combatant's speed. Used to determine who goes first in battle.

     int defense; //The defense value of the player. Used in damage calculations.

     int strength; //No description given; presumably the offensive value of the player used for damage calculation.

     int dexterity; //The dexterity of the player. Not implemented yet.

     int hp; //The current HP of the combatant.

     int max_hp; //The max HP of the combatant.

     int xp; //The current XP of the combatant.

     int level; //The current level of the combatant.

` } move_type_t;`

`typedef struct move_t {`
> int id;
> char* name;
> char* info;
> damage_type_t dmg_type;
> target_type_t stat_mods;
> target_type_t effects;
> int sp_cost;
> battle_item_t* req_item;
> int damage;
> stat_change_t* user_mods;
> stat_change_t* enemy_mods;
> move_t* prev;
`move_t* next;`