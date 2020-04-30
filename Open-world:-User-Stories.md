# RPG-openworld Integrate Design Doc and Existing Features

### Team: Nicole Avila, Carolina Calderon, Chanik Bryan Lee, Eddy Rose
----------------------------------------------------------------------------------------------------
1. As a user, I want to explore beyond the standard loaded world so that:
     + I can find items/tools to help me advance in the game
     + I can extend gameplay through more open-ended quests
     + I can increase my stats by:
        + Consuming food/potions (refer to RPG-Player Stats).
        + Winning battles (refer to RPG-Battle).

2. As a user, I want to return back to my original room after my explorations so that:
    + I can complete my original task.
    + I can store my tools in a more central location (the map will help here!).

3. As a user, I want enter new auto-generated rooms via definable objects (i.e. window, door) so that:
    + I don’t keep trying to open un-openable world objects.
    + I can navigate easily in the open world.

4. As a user, I want a map to see the growing world of chiventure so that:
    + I know my starting point was so I can return.
    + I don’t repeatedly explore old rooms.

5.  a user, I don’t want to know what tools or creatures I will find in the new room I explore so that:
    + I keep my interest in the gameplay (curiosity).
    + Chiventure is not predictable.
    + I will keep exploring in order to find tools/boost stats (I have a purpose).

6. As a user, I would like to be given a description of the room I enter so that:
    + I know how I can exit the room to explore new rooms or return to my previous room.
    + I know if I will need to engage in battle.
    + I know if there’s anything worth exploring in the room that will serve some purpose.

7. As a user, I want my stats to remain consistent between rooms unless I increase/decrease my stats by engaging in an activity in that room so that:
    + Gameplay is more consistent (continuity).
    + I don’t cheat and boost my stats by entering/exiting a room multiple times and “retry” each activity.

8. As a user, I want the state of each new room to change depending on what activities I engage there so that:
    + If I take something, the room doesn’t keep supplying the same item.
    + If I defeat something, the creature isn’t auto-spawned each time I enter (refer to RPG-Battle Systems).

9. As a user, I want to be able to transport new things between new rooms and old rooms so that:
    + I can complete tasks or quests started in another room.
    + I can prevent something from happening the next time I enter this room. (I.e. if I take the key that locks the door behind me, new creatures can't "open the door" and challenge me in battle the next time I come in. This effectively creates a safe route for the player to move in.)

10. As a user, I want a room to incorporate at least one tool or additional mission that is not dependent on my original quest and maybe an object that does help me so that:
    + I have a purpose to explore each room: either to complete my original mission or to collect "bonus" items that make gameplay interesting.
    + Room set-up is not repeated too frequently by only carrying a limited number of objects.