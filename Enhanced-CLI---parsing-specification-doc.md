# Overview

Team: Faruk Badur, Brianna Zeng, Kate Shchukina, Matteo Restuccia, Miles Gardner

Below is the specification for our enhanced CLI this quarter

## Goals

Implement a parser using [LIBRARY] which will
* recognise alternative commands (e.g. "go south" or "head south" instead of "south")
* recognise synonyms (e.g. "see" instead of "look")
* suggest commands/objects similar in spelling when a word isn't recognised
* suggest skills that are unlocked when player tries to use skills they haven't unlocked yet  
* allow for (simple) custom commands


## Alternative Commands

Using our parser, Chiventure should allow for synonyms of commands to call the same function if called.

Below are key examples:

