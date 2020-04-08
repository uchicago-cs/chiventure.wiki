This page is intended as a space to list and brainstorm possible new features for chiventure.

For most features, we have included a list of "reasons to pick this feature" and caveats, to help guide whether that particular feature can be a good fit for your interests.  

  * [WDL++](#wdl)
  * [Adding graphics/images to interface](#adding-graphicsimages-to-interface)
  * [Sound support](#sound-support)
  * [NPCs](#npcs)
  * [Enhanced CLI](#enhanced-cli)
  * [Framework for creating test games](#framework-for-creating-test-games)
  * [RPG features](#rpg-features)
  * [Custom actions](#custom-actions)
  * [Multiplayer support](#multiplayer-support)
  * [Domain-Specific Language for Game Authors](#domain-specific-language-for-game-authors)
  * [Game authoring tools](#game-authoring-tools)
  * [Support for custom scripts](#support-for-custom-scripts)



## WDL++

The World Description Language (WDL) is currently a YAML file, which was good as a simple format for the first iterations of chiventure, but which won't really scale as we add more feature to chiventure. The goal of this component is to add support for a new and more versatile format for specifying games. Senior developers would provide a lot of guidance on the specification of this new format, which we expect to be JSON-based (using the [JSON-C library](https://github.com/json-c/json-c))

Note: This format would still be a fairly low-level specification of a game. It is not yet intended to be a language that non-technical users would be able to write.

**Reasons to pick this feature:**
- You will get experience working with a third-party library
- You will get experience implementing a file format specification (understanding/implementing specifications in general is a very useful skill)

**Caveats:**
- The WDL++ specification will evolve quickly. Not the best component if you're hoping to make steady progress towards a relatively stable goal (on the other hand, knowing how to deal with rapidly changing requirements can be a valuable skill)

## Adding graphics/images to interface

chiventure currently has a purely-text based interface, but it could have a more graphical interface while still being a text adventure game engine at its core. For example, consider the following screenshot from [King's Quest](https://en.wikipedia.org/wiki/King%27s_Quest):

![King's Quest](https://i.pinimg.com/originals/b6/b7/79/b6b7794f587f7c9c88912daa89cf9263.jpg)

Notice how there is still a text-based command prompt, but a graphical interface to display images as well as text (Note: in King's Quest, you're also able to walk around graphically; that's not something we would support)

**Reasons to pick this feature:**
- You will get to evaluate multiple software libraries, and choose one to use.

**Caveats:**
- It is likely that, at most, we would have a rudimentary prototype by the end of the quarter.

## Sound support

Add support for playing background music (which could be room-dependent, etc.), as well as sound effects when certain actions are carried out.

**Reasons to pick this feature:**
- You will get to evaluate multiple software libraries, and choose one to use.
- You will probably end up learning quite a bit about sound formats, etc.

## NPCs

Right now, the game has a single player who can only interact with objects. While a game could technically have an object that represent a character in the game, you would be limited to interacting with them with the standard actions (push, pull, etc.) We should add support for [Non-Player Characters](https://en.wikipedia.org/wiki/Non-player_character), where
the player can have more meaningful interactions with these characters.

One first NPC feature that could be implemented is [dialogue trees](https://en.wikipedia.org/wiki/Dialogue_tree), so that the player can have a dialogue with an NPC, potentially revealing valuable information. For example:

```
> TALK to villager

Villager: "Welcome, stranger, what brings you to our village?"

1) I come seeking adventure!
2) I heard you make the finest ales in the continent.
3) That is none of your business!

CHOOSE ONE: 1

You: "I come seeking adventure!"

Villager: "The last person who sought adventure in our lands did not fare too well."

1) In that case, I believe I will seek adventure elsewhere.
2) Ha! Did-not-fare-too-well is my middle name!
3) Pray tell, what happened?

CHOOSE ONE: 3

You: "Pray tell, what happened?"

Villager: "They got on the wrong side of Throxar the Terrible. That's his castle south of the village, you know!"
```

There are a number of other NPC features that could eventually be implemented:

- Having NPCs move around the world.
- Having the ability to give items to NPCs.
- Battle system: NPCs could be enemies and interactions with them could turn into a duel.

**Reasons to pick this feature:**
- It will be a bit heavier on design (which can be a good thing if you're interested in that aspect of software development), and you get to define NPCs in chiventure.
- Implementation-wise, dialogue trees are a (relatively) straightforward feature that fits nicely in chiventure's existing model and interface, and which doesn't require using any external libraries, etc.

**Caveats:**
- To fully implement this feature, it will require collaborating closely with WDL++ on the format for specifying an NPC's dialogue.

## Enhanced CLI

The Command-Line Interface in chiventure is currently pretty rigid, and relies on very low-level tokenizing (with standard C functions) to parse each command. It would be nice to have a more flexible command parser, using something like yacc or ANTLR.

**Reasons to pick this feature:**
- You get to learn some basic parsing

**Caveats:**
- You need to learn some basic parsing


## Framework for creating test games

Right now, some features are effectively non-testable until they are supported in the WDL/WDL++. For example, suppose we added support for NPCs and dialog trees. While we could write unit tests for individual functions, it would be hard to test a game with NPCs until it became possible to specify NPCs (and their dialog trees) in a WDL/WDL++ file.

We need a framework to easily create in-memory games that can be used in automated tests, as well as in basic user testing. While it is already possible to use game state functions to create an in-memory game from scratch, there should be higher-level functions to easily create such games.

Those games could then be created solely within automated tests, or invoked from the CLI to do user testing.

**Reasons to pick this feature:**
- It will be a bit heavier on design (which can be a good thing if you're interested in that aspect of software development). If the design is well though out, the implementation should be (relatively) straightforward.
- Will get you thinking much harder about how software testing works (what we're proposing is basically a mechanism for easily creating [test fixtures](https://en.wikipedia.org/wiki/Test_fixture), a very common aspect of software testing).


## RPG features

If we wanted to allow game authors to write RPG-style games, there are a large number of features we could add to chiventure:

  - Player classes (monk, knight, healer, ninja, etc.) with different skills/stats
    - Each class would have a unique set of available traits and items, meaning that there would be a mechanism to block certain item types to be picked up/used by certain classes (e.g. healers can't have swords, knights can't have staffs, etc.)
  - Player races (human, orc, elf, etc.) with different factions in the world
    - Possibly different "starting locations" for each race and/or faction, with a world that is auto-generated to be similar in gameplay but different in content (i.e. still same game, but the races of the NPCs, names of regions in world would be different)
  - Player stats, such as health, experience, speed, attack, mana, stamina, charisma, etc.
  - Skill trees (unlock spells like teleportation, lock-picking, or magic light sources for some random underwater room that would put a normal torch out)
    - This could be expanded to combat spells/abilities as well if some sort of battle system is implemented
  - "Open world"
    - An increase in map size from what we have now to a more "open" world for exploration: it could be fun to look into ways to autogenerate structures and world types randomly, and then to possibly fill in the blanks with NPCs, quests, dungeons, bosses, etc.
  - Battle system with NPCs
    - Perhaps Pokemon-style battles: turn-based, can choose from one of 4 moves, try to escape, roll for seduction, use an item, etc.
    - "PvE" battles: implementing a system to have NPCs that are more difficult to battle with; bosses, etc.
  - Player statuses: these would be effects that modify a player's stats for a given amount of time or until a condition is fulfilled
    - In particular, adding support for custom statuses would likely be most beneficial
    - For example, poisoned decreasing health, fatigue decreasing movement speed, or durable increasing resistance/hit points
  - Quests: the world map would have NPCs giving out quests for the player to complete.
    - These could be as simple as "bring this item to this other NPC" to "go to this location in the world and kill this boss"
    - Reward mechanism for the quests would also be cool: when completed, the quest would give you items, gold, experience, etc.
  - Add a way to optionally give items a flavor text

To be clear, it would be infeasible for a single team to implement all of the above.


## Custom actions

chiventure currently support a set of built-in actions. We would like to allow the game author to define custom actions (beyond the standard ones)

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

## Multiplayer support

chiventure currently assumes that there is a single player. We could extend this to allow the user to control multiple players in the game, where the user could switch to a different player at any time, or only at some set points in the story. The players could also be in entirely separate worlds.

We could also add support for multiple users playing within the same chiventure world, but that is something we probably don't want to tackle until much farther on (specially since it would require non-trivial amounts of network coding).


## Domain-Specific Language for Game Authors

Right now, we envision WDL++ as being a pretty low-level file format that is easy to process programmatically, but not easy to write by a non-technical user. Ultimately, there have to ways for game authors to easily write games, without having to understand formats like YAML or JSON. A first step in that direction is defining an author-friendly [DSL](https://en.wikipedia.org/wiki/Domain-specific_language) (Domain-Specific Language) that can be "compiled" down to WDL++.

**Reasons to pick this feature:**
- Because you're effectively writing a translator from a DSL to a file format, your code would be separate from the chiventure code (but would still depend on it, because you have to translate to WDL++)
- This also means that the DSL could be implemented in other languages, not necessarily in C.

**Caveats:**
- Unless you are already familiar with parsing, DSLs, etc. this is likely to be a challenging feature involving a lot of self-guided research.

## Game authoring tools

Related to the previous feature, we may want to eventually have tools that make it even easier to write games, like map editors, dialogue tree editors, etc.

## Support for custom scripts

chiventure currently has an Action Management component that allows actions to have certain effects, where the set of possible effects is fairly constrained, and has to be baked into the chiventure code. It is effectively impossible for a game author to express actions like "if the player pushes the wall, remove the wall only if the user has three amulets in their inventory, and more than 500 coins in their money bag", unless we added support in Action Management (and in the WDL!) for expressing conditions, checking the inventory, comparing integer amounts, etc.

Ideally, game authors should have a mechanism to express these more complex conditions. One way of doing this would be with a scripting language like Lua, which is specifically designed to be embedded in other systems.

  - Lua has a C API that can be used to interact with a Lua machine inside of a C program- [documentation](https://www.lua.org/pil/24.html)
  - Potential uses for custom scripts
    - Complex custom actions (using some sort of powerful action builder API)
    - Better world generation (simple example- use a doubly-nested for loop to generate 2D grid of rooms instead of by hand, with random item placement at runtime)
    - More complex control over NPC interactions (have the NPC call functions in the Lua scripts and the scripts return complex dialog/response options in real-time instead of predefined ones)
    - If Lua has a way to interface with the internet, could be a janky way to set up cross-server interaction or even multiplayer through reflecting actions through an NPC on each side (Lua script interacts with another chiventure server running another Lua script)

**Reasons to pick this feature:**
- You get to learn Lua
- More generally, you get a lot of exposure to using APIs, which is a valuable skill to have.

**Caveats:**
- This would be a pretty challenging feature, requiring a lot of self-guided research.