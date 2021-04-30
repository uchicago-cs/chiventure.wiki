# Introduction

This document will outline how new sound modules of will be designed to load, play and manipulate sound in-game using an open source library called SDL library.

# SDL Library

SDL library is a cross-platform development library designed to provide low level access to audio, keyboard, mouse, joystick, and graphics hardware via OpenGL and Direct3D.

# Main Sound Structure  

```C
Struct Sound{
Path_to_sound_file
File_type
Duration
Name
} sound_t
```

# Hash Table Structure

```C
U hash tutorial struct:
#include “uthash.h”

struct my_struct {
    int id;                    /* key */
    char name[10];
    UT_hash_handle hh;         /* makes this structure hashable */
};
```

# Modules 
## Load Module
This module will initialize and dynamically allocate memory for the structs we will be using in our Game Sound and Edit Sound modules. We will include function to load 


### functions: 

loads sound 
Inputs: raw_file: probably .wav format 
returns: Mix_Chunk* struct 
Mix_Chunk* load_sound (raw_file); 

## Game Sound Module:

## Edit Sound Module:
The purpose of this module is to manipulate sound properties. 


```C
//If we are using a key of type int, use HASH_FIND_INT macro 
//To find a sound struct in a hash with an int key:
struct my_struct *find_sound(int sound_id) {
    struct my_struct *s;

    HASH_FIND_INT(sound_hashtable, &sound_id, s);  /* s: output pointer */
    return s;
}
```
