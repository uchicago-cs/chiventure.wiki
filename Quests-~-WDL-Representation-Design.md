In order to fully integrate the quests module with Chiventure, it is necessary to understand and design the core features corresponding to quests in the WDL. In particular, we need to create a JSON-compatible text format that allows for the specification of quests within the WDL for testing and utility purposes. This specification would require all the information necessary for using the methods of the quest module to build and create a fully functional quest ready for use in the game.

The key elements of the quest struct that need to be preserved are as follows: First, and most critically, the task tree, which details the possible sequences of tasks required to complete the quest as a whole. Secondly, the task structs themselves. Thirdly, the mission structs, which are needed to define the task structs. Fourthly, the reward struct, which is needed for the definition of both the task structs and the quest structs. Finally, some way of storing a list of prerequisite tasks and/or quests, which is necessary for both the task and quest structs.

The outline of our overall WDL representation is as follows:
* Quest <Quest ID>
    * Task ID Tree
    * List of Tasks
        * Task <Task ID>
            * Mission
                * Type
                * Info (ID of NPC/Item/Room in question)
            * Reward
                * XP <xp>
                * Item (ID of Item in question)
            * Prerequisites
                * Health <health>
                * Level <level>
                * List of IDs
        * Reward
            * XP <xp>
            * Item (ID of Item in question)
        * Prerequisites
            * Health <health>
            * Level <level>
            * List of IDs

.


As depicted in the outline above, each quest will have the following:
* A Task ID Tree, which stores Task IDs to map the tree relationships between tasks within a quest
* A list of tasks, which lists all the tasks within a quest
    * Each of these tasks contain the following information:
        * The mission of the task, which contains further sub-information on the type of mission and the target of the mission.
        * he reward upon completing the task
        * Any prerequisites for the task
            * Including health, level, and prerequisite tasks or quests
* The reward upon completing the quest
* Any prerequisites for the quest
    * Including health, level, and prerequisite tasks or quests

.


After we specify a WDL file in this way, we also need to create the appropriate methods to parse this information to create the desired output. Methods will be required to provide the following functionality:

* Build Quest from WDL
    * Build Task Tree from IDs
        * Build Task from WDL
            * Build Mission from WDL
    * Build Reward from WDL
    * Build Prereqs from WDL

