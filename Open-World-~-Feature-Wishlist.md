# **RPG-Openworld's Feature Wishlist**

***

This quarter the RPG-Openworld team was able to accomplish a lot and got a great start to the feature as a whole. This wiki page will go over what was done and what we have in mind for future openworld developers to work on if they would like. This wishlist consists of both things we think are a necessity to the openworld feature and things that may not be completely necessary.

### What Was Finished:
### *** Team 2020

***Generating a Room Into Chiventure:***

We were able to come up with a way to generate a room into chiventure. You can generate multiple rooms as well. The generation design is pretty basic at the moment but it works which is most important. You can read more about exactly how we accomplished this on our [source document.](https://github.com/uchicago-cs/chiventure/wiki/Open-World:-Source-Document)

***Building a default list of roomspec_t's:***

We needed a file to grab rooms from. We decided upon hardcoding these from a file that would automatically make the rooms for us. This allowed the generation algorithm to just grab the roomspec_t's to make rooms from. 

***The Intial Structs:*** 

The foundation of openworld was made. There may be a need in the future to change what these are doing (especially gencontext_t) but as of right now these structs hold tight what is necessary.

### *** Team 2021

### What We Wished For:
Level Oriented Generation:

UPDATE: Team 2021 has begun work on this feature. 
Relevant issues: [#882](https://github.com/uchicago-cs/chiventure/issues/882), [#982](https://github.com/uchicago-cs/chiventure/issues/982). The source document wiki page has also been updated.

As stated above, the current generation algorithm is, needless to say, somewhat simple. It generates based on only how many rooms you want and by randomly picking a room. In the future, if the generation algorithm could pull from the player's level and pick roomspec_t's based on that, it would flow much smoother and generate much nicer for more complex chiventure games. 

***Better Roomspec Groupings and Automation:***

Roomspec_t's at the moment are organized by a few hardcoded groupings such as a hallway, closet and school. These groupings can be expanded on to include dungeons and other typical game rooms. Furthermore, many of these rooms are hardcoded. It would be preferable if the rooms could be filled with items and npcs that are based on the player's level. This would greatly aid the generation as well. 

***Lazy or Eager Generation:***

As of right now, chiventure can only use the openworld module if it is "monkey-patched" in, meaning it has no true way of connecting to chiventure at the moment. This was decided since a lazy or eager implementation could potentially backfire at this stage of the project and the design would require more implementation and connection to other chiventure features such as: cli, actionmanagement and npc. 

There are a few approaches that come to mind:
1. Autogenerating when a player enters a room. (lazy)
2. Triggering autogeneration on chiventure startup (eager)
3. A WDL trigger to autogeneration (parsing)

These two implementations would greatly increase the possibility and ease of use of openworld in chiventure. 

***WDL and Speclist_t's:***

Right now, there is only a single, hardcoded speclist in default_rooms. It would be nice if there was a way for game authors to make there own speclist_t's. That would help diversify options for what rooms the author would like to generate and would help more complex games flow more smoothly. 

***

All in all, openworld is a complex feature that has a lot of implementation ahead in its future and its limits are somewhat endless. Its autogeneration can be as completed as machine learning or as simple as it is now. There are many ways it can be build upon (and we really hope you do build on it C: ) because we believe its a great feature! -RPG-Openworld Bryan Lee, Nicole Avila, Carolina Calderon, Eddy Rose 