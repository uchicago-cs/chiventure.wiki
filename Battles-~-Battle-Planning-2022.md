#Here are some of the things we would like to implement this quarter

## Auto-battle
Where: AI Module, but it’s own separate file
How: Relies on the existing battle_ai.c functions but instead makes it applied to the actual user. With this implementation, we will need to make sure that these random actions are specific to the user and still continue to maintain the player state properly. The functions for the auto battle file may not directly use the battle_ai.c functions, but instead it will most likely be very similar to those functions.
Description: Auto-battle is used whenever the player doesn’t want to manually take actions in battle. It is essentially AI vs AI.

## AI “Defensive Mode” and “find_defensive”
Where: AI Module (battle_ai.c & battle_ai.h) and battle_common.h
How: Currently there is a function called find_greedy(), which returns the most offensive move possible. This would be the reverse, where it instead returns the most “defensive” move possible. We would also need to change the enum “difficulty” to support BATTLE_AI_DEFENSIVE. However, we need to also be mindful that the AI will not just spam a damage prevention move over and over again.
Description: We want to add more customizability to our AI opponents. By adding a defensive mode, it adds a different type of difficulty opponent that will be different to fight compared to the greedy opponents. 
