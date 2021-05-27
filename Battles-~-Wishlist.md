# RPG Battle System Wishlist
## Team Spring 2021: Matthew Chang, Sonny Lee, Elsa Athiley, Adin Ilfeld, and Laura Zielinski

As of our inheriting the RPG Battle System, this is the list of features that we would like to have implemented or considered at some point in the future, either for our iteration of this system or for future inheritors.

* Potentially support reloading mid-battle
* Default moves for combat (a basic "Attack" attack)
* Potentially default items for combat use (a "Potion" item for example)
* Implement the creation of custom moves and items building off of the move_t and item_t structs
* Support reverting item-based stat changes for things like temporary stat boosters that only take effect for the duration of the battle
      * Support for the temporary stats have been made, however the code has not been integrated with the rest of the currently existing code as of 
        yet.
* Implement support for items to have effects beyond changing stats
* Implement moves potentially having effects beyond doing damage/preventing damage
* Create a framework for lasting effects such as status effects (ex: poison, paralysis, etc)
* See if WDL currently supports the battle framework, and if not, look into a collaboration
* More broad, generalized stats. Right now there exists the offense and defense stats only. (Custom dev created stat support)
    * Similarly, look into spreading this so that items and moves can interface with said custom stats.
* Move use counters (I assume something like Pokemon's PP or perhaps a resource that using moves takes away from like Stamina)