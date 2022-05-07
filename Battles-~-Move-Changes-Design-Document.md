## Currently, this is what our current move_t struct looks like

`typedef struct move {`

    battle_item_t *item;

    int id;

    // NOTE: functions to create move_new do not take into account a name

    char* name;

    char* info;

    bool attack;

    int damage;

    int defense;

    struct move *next;

    struct move *prev;

`} move_t;`

## Here are the changes we would like to add/change

`typedef enum damage_type {`

     PHYS, //A move that would inflict physical damage on the opponent.

     MAG; //A move that would inflict magical damage on the opponent. 

     NONE; //A move that does not inflict damage.

` } damage_type_t;`

`typedef enum target_type {`

     USER, //A move that targets the user.

     OPPONENT; //A move that would target the opponent.

     BOTH; //A move that targets both the user and opponent. How it affects both can be different.

     NONE; //A move that does not target the opponent nor the user that is not an attacking move.

` } target_type_t;`

`typedef struct move_t {`
     
     int id;

     char* name;

     char* info;

     damage_type_t dmg_type;

     target_type_t stat_mods;

     target_type_t effects;

     int sp_cost;

     battle_item_t* req_item;

     int damage;

     stat_change_t* user_mods;

     stat_change_t* enemy_mods;

     move_t* prev;

     move_t* next;
`} move_t;`