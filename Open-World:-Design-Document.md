# RPG-Worldwide Design Document
## Team: Nicole Avila, Carolina Calderon, Chanik Bryan Lee, Eddy Rose

***

### **Description:**
RPG-Worldwide will be focusing on implementing auto-generated rooms, items, NPCs, and other interactable world elements by using already working chiventure features and new features. The goal for this implementation is to add a new feature to chiventure that will allow the game authors to simply auto generate new rooms based on a few specifications. More about what this will look like when implemented can be seen through the user stories on the chiventure page about RPG-Worldwide. 

### **Modules:**
In order for the auto-generation implementation to work we will need to be able to work directly with the RPG teams working on battle systems, NPCs, game-state, and the WDL team. 

The highest layer module should be a module called **autogeneration.** This module will be the encompassing module that corresponds with NPC, WDL, and battle systems. This way there are not different links between those teams and our modules at different layers. Furthermore, these teams should be able to work directly with just one module of ours that way there is less complexity of use.

In autogeneration, we should implement the algorithm that will handle input from the game authors. However, this will not be the actual algorithm. The algorithm should be one layer below. Thus, below autogeneration is the meat and potatoes of the autogeneration implementation. 

The first layer below should be the autogeneration algorithm. This module can contain the logic for how the algorithm will work. It should contain any links to any other C api’s or packages. We can call this module **generation_algorithm**. 

Below the generation_algorithm, we can have any lower-level modules that contain logic for structs or other needed modules in order to create the generation_algorithm. At this time, it's somewhat hard to tell what will be needed. This may be easier to tell once implementation begins. 

This will be discussed later, but we will have a module that will work with a database that is below the generation_algorithm. That module can be called gather. It will work with a module called gather_database. 

This database will contain items, room names, and NPCs. However, these things will be organized in certain groups to prevent randomization that doesn't make sense. For example, getting a pickaxe in a throne room or getting an icy weapon in a desert. These specifications could be implemented by the game author, and there will most definitely be an option for game authors to write in their items. The problem will be linking that feature with our specifications. 

### **Generation_Algorithm**

We now need to break down the generation_algorithm. A few questions to answer first would be:
What should it return? 
What are its parameters?
What structs and other modules should it require?

Thinking about question (1), “What should it return?”,  we know that the generation_algorithm should return a room. However, what should be the format of that room? Should that room be in WDL format? Should it be in a separate format that maybe another module should parse so that it can be used in different ways?

Let’s choose the first option, returning in WDL format. If we return in WDL format, the game author will be directly able to paste straight into the world generation. However, what if other implementations want to be able to use the generation_algorithm for other uses. For example, the battle systems team wants to use the generation_algorithm to generate only NPCS for a mock battle. Would it be inconvenient to have them generate a room in WDL so that they can use these NPCs for a mock battle? 

I think the best option, for sake of complexity, would be to just have the generation algorithm return a WDL file because this way it keeps the complexity of the algorithm down and limits the range of types of returns.

Now, let’s look at question (2), “What are its parameters?”, to answer this question we need to look at what we are returning. We are returning a WDL file that has an id for a room, some amount of NPCs inside, and some type of items. Let’s take a look at NPC’s first, say we wanted to autogenerate some NPCs in a room. Well, the amount of NPCs that will get generated in that room may depend on a few things:
* The type of room
1. Boss
2. Loot
3. Non-hostile
* The level of that room (I just decided that this is here)
0. there are no NPCs at all
1. there is some randomness but a threshold for the amount
2. there is another threshold and amount but random as well

Now, if we look at items, this approach seems to hold as well. The level of the room could increase the level of those items, and the type of room will determine the items. 

We have been talking a lot about items and NPCs. Few questions you may have: 
1. Where are we getting these items and NPCs?
2. What are the different types of rooms?
3. What are these levels and how are they determining “randomness and thresholds”

In answer to questions (1) and (2), we know that these rooms and items and NPCs must be hardcoded somewhere. We cannot just create these every time, that would be difficult and messy. Thus, we have a few options. We can have a database that has some giant lists of NPCs and items and rooms. This way it will pull these NPCs and items directly from there and we won't run into problems in creation. In response to (3), these levels will most likely be determined by the player-stats level. This way rooms will increase in difficulty based on the player not because they were hardcoded that way.
