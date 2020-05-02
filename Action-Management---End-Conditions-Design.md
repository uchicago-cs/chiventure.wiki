# Team Action Management - End Conditions Design (Eric Chang)
***
## Introduction
As of writing this, the only way to end a game is if a player moves into a "final room." This document describes the design of an additional game-ending mechanism: the game ends if specific items have been interacted with such that their attributes have been changed to an "end state." After the implementation of this feature, a game can end in three different ways:
1. A player moves into a "final room"
2. Specific items have been interacted with appropriately
3. A combination of the above two methods
***
## Basic Idea