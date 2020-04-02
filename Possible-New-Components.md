This page is intended as a space to list and brainstorm possible new components for chiventure. 

- WDL++
- Displaying graphics and images (without necessarily being a full-fledged GUI)
- Sound support. Playing background music and sounds on certain actions.
- NPCs
  - Dialogue trees
  - Battle system- NPCs could be enemies and interaction with them could turn into a duel
- RPG features
  - Player classes (monk, knight, healer, ninja, etc) with different skills/stats
  - Player stats, such as health, speed, attack, mana, charisma, etc
  - Skill trees (unlock spells like teleportation, lock-picking, or magic light sources for some random underwater room that would put a normal torch out)
    - This could be expanded to combat spells/abilities as well if some sort of battle system is implemented
  - Battle system with NPCs
    - Perhaps pokemon-style battles- turn-based, can choose from one of 4 moves, try to escape, roll for seduction, use an item, etc
  - Player statuses- these would be effects that modify a player's stats for a given amount of time or until a condition is fulfilled
    - In particular, adding support for custom statuses would likely be most beneficial
    - For example, poisoned decreasing health, fatigue decreasing movement speed, or durable increasing resistance/hit points
- Custom actions. Allow the game author to define custom actions (beyond the standard ones)
  - Might require a non-trivial rework of Action Management, but could be better for long-term customization/sustainability
    - Create 2 new items under the header of Action Management: Action Sequences and Action Blocks
    - Action Block- the smallest possible unit of change on the game state, for example:
      - generate a random number between some range
      - assert some condition, exiting the sequence if failed
      - changing the count of a certain item in a player's inventory by `<int>`
      - changing a player's gold count by `<int>`
      - changing a character's stat value by `<int>` (such as decreasing a player's health by 3- in fact, a player's gold could be treated as a stat with this system)
      - changing the state of a an object (door open to closed)
    - Action Sequence- a sequence of Action Blocks. These would correspond to Actions as they are now. They would need to be made up of 1 or more Action Blocks
      - a lifesteal action that generates a number `i` between a range, decreases the health of target 1 by `i`, and increases the health of target 2 (the caster) by `i` or `.5 * i`
      - a heal action could increase a target player's health by some number, and reduce some player's mana by some number
      - a door open could change the door's state from open to closed (and optionally, decrease a player's count of door keys by 1)
    - So, custom commands could easily be implemented by creating a sequence of actions that either takes in designated variables and chains together Action Blocks with either hardcoded values or variables (and additionally, the current actions could be swapped over to this system as well)
    - in particular, this would make Lua scripting much more powerful, since some of the action sequence chaining that deals with setting variables/other internals could be left in Lua
    - example custom action (probably too complex for this year, but should demonstrate the flexibility of Action Blocks and Sequences since the only Action Blocks needed are `generate_rand`, `assert`, and `stat`):
```
{
    "action": "LIFESTEAL <target>", // designate the LIFESTEAL command with 1 variable- target
    "help": "Steals 2-10 health from the target and restores it to the user", // for displaying in the help screen
    "environments": [ "combat" ], // allow this command only in a combat environment
    "sequence": 
    [
        { "block": "assert self mana 4"}, // see if the user has 4+ mana left, otherwise exit the sequence (self refers to the user)
        { "block": "stat self mana - 4"}, // see if the user has 4+ mana left, otherwise exit the sequence
        { "block": "generate_rand i 2 10"}, // generate a random number between 2 and 10 and store in i
        { "block": "stat target health - i" }, // decrease the target's health by i
        { "block": "stat self health + i" }, // increase the caster's health by i
    ]
}
```
- Multiplayer support
  - Multiple players controlled by one user, where all the players inhabit the same world, or potentially separate worlds
  - Multiple users playing the game at the same time
- Hints
- Game building software
- Support for custom scripts (Lua?)
  - Lua has a C API that can be used to interact with a Lua machine inside of a C program- [documentation](https://www.lua.org/pil/24.html)
  - Potential uses for custom scripts
    - Complex custom actions (using some sort of powerful action builder API)
    - Better world generation (simple example- use a doubly-nested for loop to generate 2D grid of rooms instead of by hand, with random item placement at runtime)
    - More complex control over NPC interactions (have the NPC call functions in the Lua scripts and the scripts return complex dialog/response options in real-time instead of predefined ones)
    - If Lua has a way to interface with the internet, could be a janky way to set up cross-server interaction or even multiplayer through reflecting actions through an NPC on each side (Lua script interacts with another chiventure server running another Lua script)