Review of current code and how it relates to the future implementation of battle systems. 

Review by component: 
1. Checkpointing
* Do we want to support reloading game mid-battle? This would involve changes to the checkpointing code. 
2. WDL
* Dev can specify whether they want battle in their world at all
* If so, allow them to enter custom moves, weapons , spells, etc 
* We will also have base attacks if they choose not to enter custom ones
* Overall, it seems that our ideas are mostly supported by WDL at the moment, though we'd need to add the battle option and ways to specify moves
3. Game-state
* lasting effects from battle?
* currently items with attributes - maybe adapted for items with certain battle effects
4. Actions
* moves or item usage can take advantage of current action management - e.g. the use action for moves and items
5. CLI
* ask for attack enemy with [item] support
