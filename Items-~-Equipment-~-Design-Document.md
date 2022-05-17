# Battle Items and Equipment Design Document


`typedef struct battle_item {`

    int id;

    bool is_weapon;

    int effectiveness_decrement;

    int quantity;

    int durability;

    char* name;

    char* description;

    bool battle;

    int attack;

    int defense;

    int hp;

    struct battle_item *next;

    struct battle_item *prev;

`} battle_item_t;`