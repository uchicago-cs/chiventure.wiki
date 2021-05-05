# Complex skills

The current implementation of skill effects supported by chiventure only assumes that one effect with a fixed amount of damage or modification and duration can be executed at a time. However, most RPGs (and other types of games) have the capability to use skills with several skill effects, creating **complex skills**. 

There can be several types of complex skills that we can implement in chiventure. The most common ones, as well as the easiest ones to incorporate into skill effect execution, are _combined skills_, _sequential skills_, _random skills_, and _conditional skills_. 

While we are unable to execute several skills at the same time with the current implementation, complex skills can be executed in order, where one complex skill consists of several simple skill effects are executed one by one while a given condition is true (for example, if the first attack that works 70% of the time is successful).

# Types of complex skills

## Combined skills

This is the most common type of complex skills that can be incorporated into games. As an example, in Divinity: Original Sin II, an action RPG developed on 2017, skill crafting is supported, where a player can create a new skill by combining two different types of skills (an elemental skill and a non-elemental skill). While such a complex implementation of skill crafting is a goal for the future in the development of chiventure, we can combine skills so that they are technically executed at the same time, but implementation-wise executed in order. 

Some examples:

* Deal 20 damage and incapacitate a victim for 30 seconds
* Modify two player statistics at the same time (e.x. health and combat)
* Poison the target for 60 seconds with 20% probability AND deal 10 damage

Current ideas for designing implementation for combined skills mostly involve utilizing simple boolean logic, so that if one skill is unable to be executed, the other one is still able to applied. For this, we can utilize the current skill_execute() function in skill.c that returns 0 if the skill execution was successful and 1 otherwise. If we can change the return type in that function to bool instead of int, we can add simple OR conditional statements (if skill_1 or skill_2 is true) to execute combined skills. That way the skills in the actual game will be applied at the same time and the execution function will return true if any of the skills were executed.

Combined skills can also consist of a combination of several simple and/or complex skills (we are currently thinking or setting a limit of 5-10 skills, since a combined skills can also include several combined or sequential skills). We are in progress of designing the combined skill implementation so that combined skills consisting of complex skills can be supported in the future without changing the existing code too much. 

## Sequential skills

Sequential skills are very similar to combined skills, but are meant to be executed in order within the game itself. The key difference between sequential skills and combined skills is that the execution of the next skill incorporated into a sequential skill is impossible if the execution of the first skill fails. An example of a sequential skill can be dealing 40 damage with 50% success rate, and if the attack is successful, the enemy is also poisoned / incapacitated for a certain amount of time. 

There implementation that can be used for sequential skills also involves simple boolean logic (similar to combined skills), but instead of using OR conditions in the skill_execute() function, we can use AND (if skill_1 is true AND skill_2 is true) so that the function only returns true if both skills were successfully executed.

## Conditional skills
_Heads up: While the rest of the wiki article above reflects well-discussed ideas, the ideas below are much more work in progress (and certainly subject to change)._

For the most part, the skill effects above are missing one thing: context. RPGs often include skills that are aware of the world they exist in. Consider the following example skills we may want to implement:
- "Holy Blast: Deal 20 damage if the target is undead, or deal 10 damage otherwise."  This skill somehow needs to determine if the enemy has a specific attribute ("undead") before splitting into one of two options.
- "Enrage: If the player is below 50% health, gain 30 physical attack."  In this case, the skill checks something about the player before proceeding.
- "Impatience: Gain strength equal to the number of rounds that have passed this combat."  This skill is particularly tricky, since the effect's strength depends directly on the result of any check on the world. 

While some of the details of these effects might be challenging / overly specific, this pattern of skills that depend on context is common and is something we would definitely like to support at some point (even with limited conditions).

Somehow, we need the information to flow from skill effect to skill effect; how might we do this?

### Sequential Skills get a lot of Work Done
In some sense, sequential skills already have some of the capabilities of conditional skills: they stop executing once one skill fails.  What if we added a type of effect (although perhaps the name has lost its meaning, effect_component might be more accurate) that looks at the world, and either fails or succeeds depending on what it sees.

Consider the *Enrage* effect again; if we somehow had a skill with execution logic that looked like this:
```
// Pseudocode
if (player_below_50_health):
    return SUCCESS;
else:
    return FAILURE;
```
We would simply be able the put that in a sequential effect.  If the check failed, the sequential effect would halt; if it succeeded, the trivial "gain 30 physical attack" would trigger.

### Otherwise
This strategy won't work for every skill; consider next the "Holy Blast" Skill (Technically, this could be implemented with sequential logic: Deal 10 damage, then check if the opponent is undead, then deal 10 damage; however, 2 attacks dealing 10 damage could be handled differently than 1 attack dealing 20).

Sometimes, failure of a sub-effect doesn't mean the whole effect fails.  We need something like an if-else block in our logic (though I will advocate for making it a switch statement later).  For now, I will call it the "Either" effect.  The either effect is structurally quite simple; it points to three sub effects (which can be any type of effect themselves, perhaps even another either if we really went off the deep end).  The first one is the "if", it executes (maybe just looking at the world, maybe actually doing something), and returns either a success signal or a fail signal.  On success, the "then" pointer executes, on failure, the "else" pointer executes (at some point, we have to decide what the Either effect returns itself, it is not obvious what it should do).

### Reading the Room
> if we somehow had a skill with execution logic that looked like this...

This may be the hardest part of conditional skills; while figuring out something about the world is relatively easy (with access to the chiventure_ctx object), being able to allow the game devs to specify what they are looking at will be very tricky.

Let's add a class of effects (effect_components) called "Readers", each of which looks at something in the world and returns a value (a bool, or SUCCESS / FAILURE, for now) to be used by the parent effect.  Perhaps we have one that looks at stats, one that looks at attributes, and so on. If each reader only has one thing it looks at, this actually might be quite feasible.  For the "Holy Blast" effect, we might expect the construction of such a reader to look like this:
``` 
//Pseudo code
new_attribute_reader_effect("undead", SINGLE_TARGET_TYPE);
```

The SINGLE_TARGET_TYPE tells the reader to go to "whatever the player is targeting," and to check it for the "undead" attribute. While this may still seem hard, note that finding the target is something many skills have to do, and accessing the attribute would be easy after that.

### Complex information flow

_This section is under construction_

## Random skills

_This section is under construction_