# Proposed Interactions between Modules 
Based on our Proposed Ideas for Graphic Design, this document is intended to aid in the implementation of graphics and the implementation of proposed functionality that can be found in document [Graphics: Design Plan](https://github.com/uchicago-cs/chiventure/wiki/Graphics:-Design-Plan) which can be found on the wiki

## Map Functionality: 
#### Intended Function: 
<pre>Show an updated map in the corner which would indicate objects, enemies or NPCs in the room </pre>
#### Modules Needed:
<pre><strong>item.h</strong>: From item.h we can access item structs with item specific information
<strong>game.h</strong>: From game.h we can access player structs with player specific information
<strong>path.h</strong>: From path.h we can access the paths between rooms to correctly construct the map
</pre>

## Player Stats Functionality:
#### Intended Function: 
<pre>To display updates on the characters HP, name, and level </pre>
#### Modules Needed:
<pre><strong>player.h</strong>: From player.h we can access player information including name, level, health and XP
</pre>

## Battle/Interactions Functionality:
#### Intended Function: 
<pre>To display interactions between player and NPCs</pre>
#### Modules Needed:
<pre><strong>npc.h</strong>: From npc.h we can access item structs with NPC specific information such as 
       name, dialogue trees and other stats
</pre>

## Pocket/Inventory Functionality:
#### Intended Function: 
<pre>To display items in the inventory or other items on the character </pre>
#### Modules Needed:
<pre><strong>player.h</strong>: From player.h we can access item structs with player information such as a hash 
          table of items in the inventory
</pre>

<br><br>
<br><br>
<p align="center">
Last Revision: 5/3/2020
<br>
Authors: Xavier Valencia and Abby Herman
<br><br>
<strong><em> Information will need to be updated as modules change as well </em></strong>
</p>
