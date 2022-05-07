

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