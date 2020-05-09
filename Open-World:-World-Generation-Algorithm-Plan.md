# RPG-openworld World Generation Algorithm Implementation Plan
## Team: Nicole Avila, Carolina Calderon, Chanik Bryan Lee, Eddy Rose
***

### **Brief Overview:**

The world generation algorithm is an algorithm designed to auto-generate rooms with items and NPC's based on specifications to the algorithm and by the game author. It will be able to create a room like a hostile dungeon room that lies as a filler between two custom-designed rooms or it can auto-generate many rooms to give a player a chance to level up or gather items. 

### **Implementation Plan:**

Stage 2:
Our algorithm in its earliest stage, which is this sprint, will only be able to autogenerate one simple type of room. The room specifications will be hard-coded in and the autogeneration algorithm will simply just create however many of that room.

Stage 2:
The algorithm will begin to generate NPC's in the rooms as well. Also, the algorithm can generate paths for in between rooms. Also, it will begin taking account of the player's level as well, giving the algorithm a bit more functionality to handle the player's level and generate accordingly. 

Stage 3:
With all the meat potatoes being able to be generated, NPC's, items, rooms, the algorithm will now implement some random functionality to diversify the outputted rooms. What should these parameters be to change the output?

Stage 4:
The files from which the algorithm pulls from are fully fleshed out and the algorithm can generate any types of rooms and implement them directly into a set of already coded rooms. It can also be used to generate rooms in the midst of a game.