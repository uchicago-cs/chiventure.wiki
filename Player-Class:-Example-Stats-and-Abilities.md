**NOTE: Prefab classes are currently being worked on (#867), so the stats and information presented here may be out of date as we figure out what we can and will end up implementing.**

# Overview and Description 
We currently envision classes customizing 3 aspects of gameplay: stats, non-combat abilities, and combat-specific abilities.

### Stats
Basic stats could vary by class and include aspects such as:
* Health
* XP
* Speed
* Physical Defense
* Physical Attack
* Ranged Attack
* Magic Defense
* Magic Attack
* Magic Energy

### Non-Combat Abilities
Non-combat abilities incorporate features such as exploration, item discovery, additional information, or# other gameplay progression related activities. We plan on coordinating with the rpg-skill-trees team to see how these types of abilities could be unlocked progressively throughout a game.

### Combat Abilites
Combat abilities fall within the scope of battle, and will contain stat boosters, special attacks, or other such unique battle elements. We will coordinate with rpg-battle-system to figure out how to incorporate such skills, as well as with rpg-skill-trees to again see how these types of abilities could be unlocked progressively.

# Sample Classes

We have drafted a few examples of stats, combat abilities, and non-combat abilities for basic sample classes we hope to offer to game developers.

## Warrior
### Stats:
* 25 health
* 0 XP
* 10 speed
* 15 Physical Def.
* 25 Physical Attack
* 5 Ranged Attack
* 5 Magic Def.
* 5 Magic Attack
* 15 Magic Energy

### Non-combat abilities:

**Warrior’s Instinct:** Through his or her tried experience in battle, the warrior can detect the stats of an incoming enemy before entering the battle.

**Warrior’s Force:** The warrior can use his or her skill with weaponry to smash through some smaller obstacles.

### Combat abilities:

**Berzerk:** The warrior becomes enraged and enters a frenzy state lasting three turns.
* +10 Physical Attack for 3 turns.
* -5 Physical Defense for 3 turns.
* -5 Magic Defense for 3 turns.

**Melee Strike:** Basic attack for the warrior class.
* Base damage: 5 Physical

## Monk
### Stats:
* 22 health
* 0 XP
* 14 speed
* 14 Phys. Def.
* 20 Phys. Attack
* 8 Ranged Attack
* 5 Magic Attack
* 25 Magic Def.
* 20 Magic Energy

### Non-Combat Abilities
**Linguistic Training:** From your training as a monk, you have studied other languages and are able to understand people speaking a different language.

**Religious Knowledge:** You are highly knowledgeable about your chosen religion from years of practicing. NPCs of the same religion will be friendlier to you.

### Combat Abilities
**Roundhouse Kick:** Give your opponent a good kick. 
* 4 Physical Damage

Uppercut - A punch to the head, with extra magical force. 
* Base Damage: 3 Physical, 3 Magic
* Cost: 1 Magic Energy

Inner Peace - Use your training to steady yourself and recover your body. 
* Base Effect: +5 Health 
* Cost: 2 Magic Energy

## Sorcerer

### Stats:
* 15 Health
* 0 XP
* 14 speed
* 10 Phys. Def.
* 5 Phys. Attack
* 5 Ranged Attack
* 20 Magic Def.
* 20 Magic Attack
* 45 Magic Energy

### Non-Combat Abilities:

**Detect Magic:** Can be used to determine if there is a magic item in the room the player is currently in.

**Throw Light:** Momentarily cast a ball of light into the player’s current room.

### Combat Abilities:
**Magic Bolt:** A small bolt of magic. 
* Base Damage: 5 Magic
* Cost: 1 Magic Energy

**Sorcerer’s Defense:** Create a thin magical barrier.
* Base Effect: +2 Physical Defense for 5 turns. 
* Cost: 3 Magic Energy

**Slowing Goob:** Covers your opponent in a mysterious goop. 
* Base Damage: 3 Magic 
* Base Effecct: Opponent Speed -2 
* Cost: 5 Magic Energy

# Ranger
### Stats:
* 20 health
* 0 XP
* 15 speed
* 10 Physical Def.
* 10 Physical Attack
* 20 Ranged Attack
* 5 Magic Def.
* 5 Magic Attack
* 20 Magic Energy

### Non-combat abilities:
**Scouting Affinity:** By using his or her refined recon abilities, the ranger can occasionally find hidden paths to a destination.

**Expert Forager:** The ranger is able to masterfully ration consumable items, making their effects 10% more pronounced.

### Combat abilities:
**Get to a Vantage Point!:** The ranger loses a turn searching for a good location, but on the following turn is extremely well positioned.
* Forfeit current turn.
* Immune to Magic Damage and Physical Damage on next turn.
* +5 Ranged Attack on next turn.

**Arrow strike:** Basic attack for the ranger class.
* Base Damage: 5 Ranged

**Piercing Shot:** Advanced attack for the ranger class.
* Base Damage: 4 Ranged
* Base Effect: Ignores 50% of enemy armor.

