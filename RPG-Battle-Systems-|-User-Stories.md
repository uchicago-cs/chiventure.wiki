# RPG-Battle System User Stories
### Team: Alex Sheen, Celia Anderson, Isaaq Khader, Nathaniel Martinez, Sophie Veys

As a user...
1. I want to choose to battle NPCs so that we can interact with them:
2. I want to encounter random NPC battles so that the user can level up and be challenged:
3. I want my items to affect the battles so that:
    * Items increase my battle stats such as strength or health
    * Items are requirements for possible attacks
4. I want my battles to be turn-based so that:
    * Battles alternate between player and NPC, starting turn potentially based on a speed stat
5. I want different kinds of attacks so that:
    * There is Offensive vs. Defensive
    * Variable categories allow for unlimited elements / types / classes of moves (e.g. regular, special, magic, ninja, water)
6. I want status effects so that
moves can cause / clear status effects
7. I want moves to have a counter of uses so that it limits their use
8. I want these as possible actions when I type into the terminal so that I can use:
    - MOVES
        * USE [MOVE] -- uses a move
        * LIST -- lists all of my moves (cap at N moves)
        * INFO [MOVE] -- lists information about move
    - ITEMS
        * USE “name of item”
        * LIST -- lists my items
        * INFO -- lists information about an item
    - ENEMY
        * STATUS -- gives any effects currently on them
        * INFO -- lists information about the enemy (hp, attack, etc.)
9. I want custom death results or messages so that we know if:
    * The NPC or player dies
    * The NPC or player is “defeated”
10. Battle Example:  
You encountered Minion David!  
ENEMY INFO  

> NAME: Minion David  
> TYPE: Water  
> HP: 25  
> ATK: 10  
> DEF: 10  
> SP ATK: 10  
> SP DEF: 10  
> SPEED: 10  

MOVES LIST  

Move List  
> Slash: ATK 90 -- Normal  
> Take Down: ATK 100 -- Normal  
> Leaf Blade: SP ATK 60 -- Grass  
> Protect: --  

MOVES INFO Take Down  

> Take Down: A move that brings down the enemy with a crash! Has recoil damage  
> Type: Normal  
> ATK: 90  

MOVES USE Take Down  

> Player used Take Down!  
> Minion David lost 15HP!  

> Minion David used Poke!  
> Player lost 3HP!  
> It wasn’t very effective…  

ITEMS LIST  

ITEMS:  
> Potion of Healing  
> Key  
> Compass  

ITEMS INFO Potion of Healing  

> Potion of Healing: Heals the user for 20HP  

ENEMY STATUS

> Minion David has no effects! 

MOVES USE Leaf Blade

> Player used Leaf Blade!  
> Minion David lost 30HP!  
> It was super effective!  

> Minion David has fallen.  
> You Win!  

(ONLY IF THE ENEMY DOESN’T DIE)  
> “Wow, you really showed me!” - Minion David  

> You found a Potion of Healing  
> You gained 20 EXP!  

LEVEL UP!  
(Show stat changes?)  
> HP: 30 -> 31  
> ATK: 25 -> 25  
> DEF: 23 -> 24  
> SP ATK: 21 -> 23  
> SP DEF: 16 -> 17  
> SPEED: 24 -> 25  


