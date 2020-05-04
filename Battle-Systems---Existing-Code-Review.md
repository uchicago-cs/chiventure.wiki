Review of current code and how it relates to the future implementation of battle systems. 

Review by component: 
* Checkpointing
1. Do we want to support reloading game mid-battle? This would involve changes to the checkpointing code. 
* WDL
1. Dev can specify whether they want battle in their world at all
2. If so, allow them to enter custom moves, weapons , spells, etc 
3. We will also have base attacks if they choose not to enter custom ones
4. Overall, it seems that our ideas are mostly supported by WDL at the moment, though we'd need to add the battle option and ways to specify moves
* Game-state
1. lasting effects from battle?
2. currently items with attributes - maybe adapted for items with certain battle effects
* Actions
1. moves or item usage can take advantage of current action management - e.g. the use action for moves and items
* CLI
1. ask for attack enemy with [item] support
