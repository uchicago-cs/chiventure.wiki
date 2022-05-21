# Team Action Management - Action Types
## Introduction
This Wiki explains the different actions available and how the actions are split into different types. Additionally, some actions have synonyms that ultimately perform the same action.

## Relevant Files
```action_structs.h```
```actionmanagement.h```
```actionmanagement.c```

## Kind 1 Actions - ITEM actions
Kind 1 actions are actions that are performed on an item. For example, eat item.

Kind 1 actions:
* OPEN
* CLOSE
* PUSH
* PULL
* TURNON
* TURNOFF
* TAKE
* PICKUP
* DROP
* CONSUME
* USE
* DRINK
* EAT

Kind 1 synonyms:
* pickup is equivalent to take
* use, eat, and drink are equivalent to consume

## Kind 2 Actions - PATH actions
Kind 2 actions are actions that are performed on a path. For example, walk path.

Kind 2 actions:
* GO
* WALK
