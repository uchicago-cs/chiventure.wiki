This document is aimed at determining the feasibility of using Libzip to compress several JSON in the directory structure we are planning to have for WDL++. Currently, we can only support using a single file as the parser in libobj has a path to a file for the directory as the parser assumes the existence of only one file. Clearly, this will need an overhaul for a better system to store JSON objects if we are planning to include several features such as sounds and graphics that will require images to go with the JSON files and the information stored will have to be spread across several JSON files for the RPG teams. Using libzip is a possible solution to the storage of multiple files.

# What does libzip do?

https://libzip.org/documentation/libzip.html

Summary:
Libzip has open and close commands used to open and close zip archives. 
When Libzip is open, you are able to add files and directories, and use zip_source_file to modify specific files. However, this seems like an action that the game_state team and other teams who are adding items and other objects would need to know how to do. So a downside to using Libzip could be requiring teams to know how to use libzip to access files as this will be harder to implement than the current method of writing the text onto the object file but it shouldn’t be too hard to use and is a useful tool to access zip files while in C.

# Why use zip rather than leaving the files unzipped?

Source: https://www.winzip.com/win/en/aboutzip.html 
Using zip will compress the files to make certain actions faster. One of these actions is storing data, where storing compressed files will be more efficient in the long run compared to not zipping up the files. Speed will matter when more components to the game get added through various RPG teams and sound/image teams as that will require more data to be saved/loaded.

The compressed files also save space, therefore making it possible to save a larger amount of components of the game.

# Is libzip the best zip file editor in C?

I looked into possible alternatives to libzip. One of them was kuba--/zip. Source: https://github.com/kuba--/zip
This tool seems to have some of the commands in libzip just under different names. An advantage this alternative provides is sample uses of the library to make implementation easier. However, the functions that this alternative provides is limited. This alternative emphasizes being simple, but this will give up some of the functionality that libzip provides such as providing functions to unchange recent changes, functions that handle zip errors, and more. **So based on my findings, libzip is the best file editor that has a decent usage.**
