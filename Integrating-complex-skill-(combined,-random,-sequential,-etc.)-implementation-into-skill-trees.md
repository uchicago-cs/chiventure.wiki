# Complex skills

The current implementation of skills supported by chiventure only assumes that one skill with a fixed amount of damage or modification and duration can be executed at a time. However, most text adventure games (and other types of games) have the capability to apply several skills at once, creating **complex skills**. 

There can be several types of complex skills that we can implement in chiventure. The most common ones, as well as the easiest one to incorporate into skill effect execution, are _combined skills_, _sequential skills_, _random skills_ and _conditional skills_. 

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

## Random skills