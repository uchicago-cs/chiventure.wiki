This page is a work in progress, and will eventually be the design document that will provide guidance during implementation. It will specify the data structures and functions provided and required by the skill trees module. 

<details>
<summary>Initial Ideas</summary>
Most likely will be made from directed graphs
Either that or two lists inside of a skill struct: list of prerequisite skills for this skill, and a list of skills unlocked after this skill. 

Different types of structs that we’ll have:
Global directed graph that, once the game is created, does not change
This is edited when the game maker is specifically working with skills.
Individual, player-based skill-list that can have skills pushed and possibly popped in/out
This is edited when the game maker is designing the world and wishes to implement skill trees into that world. 

//a skill is: active or passive - layer uses it, or its a tiny blob that affects player stats
//all skills have description
//if active, the skill has an effect on usage, whether in the battle system or in the open world.
//if passive, it can affects player stats


List of player’s active skills, unique to each character:
Players_active_skills[20] (where 20 is the max number of active skills obtainable)
List of player’s passive skills, unique to each character:
Players_passive_skills[20] (where 20 is the max number of passive skills obtainable)

Functions needed in regards to this:
	1) Push a skill into one list
	2) Pop a skill from one list
	3) Create these lists — used when the game is created
	4) Free these lists — used when a game is deleted
	5) Activate passive skills — Activates all passive skills in the list
	6) Has skill — Returns true or false, based on whether the skill is unlocked or not.


Player’s skill, unique to each character:
Struct {
	//Skill name // Name of the skill
	//Current level // level of the skill - You can level up skills
	//Current experience // Percentage out of 100% to how close the player is to leveling up
	//String description // Description of the skill
	//Function ability // Either a string to be parsed or a function pointer.
	
} player_skill

Functions needed in regards to this:
	1) Call skill — Activates the ability inside of the skill, whether passive or active.
		I.e., if passive, it’s called right when the level/world is created, and never ends.
	2) Increase a skill’s experience
	3) Increase a skill’s level
	

Overall skill tree, shared by every player:
Struct {
	//Skill name // Name of the skill
	//Dependencies // Which skills are required to unlock this skill
	//Skills unlocked after// Skills that have this struct’s skill as a dependencies. 
	//Max level // Max level that this skill can be. 

} skill_tree

Functions needed in regards to this:
	1) find_requirements — A player calls this when they want to know how to get a skill.
	2) find_unlockables — A player calls this when they want to know what they can get after they unlock this skill.

Functions that we need: 
get_skill(char* skill_name):
Returns a skill struct.
create_skill(char* skill_name):
Returns a skill struct after mallocing it.
free_skill(skill_struct* skill_name):
 Frees a skill struct.
</details>

Player stats will allow us to link to the Exp gain functions in their work in order to implement a level-up system inside of playerstats, if we wanted to. Additionally, cooldown systems/how much damage a skill does is not something that playerstats will be working on but instead will be something that battle systems might be working on, so that is something we still need to figure out. 