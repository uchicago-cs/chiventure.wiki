# Introduction

This document will outline how new sound modules of will be designed to load, play and manipulate sound in-game using an open source library called SDL library.

# SDL Library

SDL library is a cross-platform development library designed to provide low level access to audio, keyboard, mouse, joystick, and graphics hardware via OpenGL and Direct3D. More information could be found [here](https://www.libsdl.org).

# Main Sound Structure  

```C
typedef struct Sound{
char* Path_to_sound_file
char* File_type
int Duration
char* Name
} sound_t
```

The current sound structure includes Path_to_sound_file, File_type, Duration, Name. Path_to_sound_file will locate the directory where the sound folder will be. File_type will specify the sound file extension that will be used. Duration describes the length of the sound file to be played. Name specifies the name of the sound that will be used.

# Modules 
## Load & Save Module
This module will initialize and dynamically allocate memory for the structs we will be using in our Game Sound and Edit Sound modules. We will include function to sve 


### functions: 

```C
'''
loads sound 
Inputs: 
- raw_file: probably .wav format 
returns: 
- sound_t* struct 
'''
sound_t* load_sound (raw_file); 

(What if we load the file straight into the hash table and the user will only call the sound's 
hash id instead of the sound_t* struct? 
I feel like having to switch between the hash table and sound_t* struct can be confusing to the user.) 

(How to interact with the hash table? Should it store the sound_t* structs (which would require loading all the 
raw files and would take time & space) or should it only store only a path_to_file and then we load it after 
calling it?) 
'''
frees sound 
Inputs: 
- sound_t* sound to free 
'''
void sound_free(sound_t* sound); 


''' 
saves edited sound as raw file 
Inputs: 
- the sound_t* sound to save 
'''
void save_file(sound_t* sound); 

'''
saves raw file to hash table (uses raw file to ensure the file can be accessed next time) 
Inputs: 
- the raw file to save 
- hash_table: the hash table to add the raw file to 
'''
void save_to_hash(raw_file, uthash* hash_table)
```


## Game Sound Module:
This module will provide functions that play and pause the loaded sounds in game.


### Functions:
play sound
Inputs: Sound struct
Returns: Plays the sound file in the given struct

```C
'''
Plays sound 
Input: 
delay (int): time to delay before playing the sound when the function is called
sound: (char*) the hash id of the sound 
'''
void play_sound(char* sound, int delay); 
```

pause sound
Inputs: Sound to be paused
Returns: Pauses the sound  

## Edit Sound Module:
The purpose of this module is to manipulate the sound properties, including Path_to_sound_file, File_type, Duration, Name. 
```C
'''
set a new volume for the sound
Inputs: 
- sound_t* sound: the sound to change volume for
- volume: the volume to be set
'''
void set_volume(sound_t* sound, volume); 


'''
get the volume for the sound 
Inputs: 
- sound_t* sound: the sound 
Outpus: 
- integer representing volume 
'''
int get_volume(sound_t* sound);


'''
clip a duration of sound 
Inputs: 
- sound_t* sound: the original sound 
- start: start time of the new sound 
- end: end time of the new sound 
Returns:
- sound_t*: new sound object with clipped duration 
'''
sound_t* clip_sound(sound_t* sound, int start, int end); 
(note: start, end maye not be in form of int but some time-related struct) 
```
 
# Hashtable

Hash table will be used to store Sound structs information. To implement the hash table, uthash.h will be used. More information could be achieved from [here](https://www.cs.bu.edu/~jappavoo/Resources/psml/apps/hashy/uthash/doc/userguide.html).

## Hash Table Structure

The hash table of Sound struct will look like the following.

```C
U hash tutorial struct:
#include “uthash.h”

struct my_struct {
    int id;                    /* key */
    char name[10];
    UT_hash_handle hh;         /* makes this structure hashable */
};
```

## Hash Table Function

find_sound() finds the sound 
```C
//If we are using a key of type int, use HASH_FIND_INT macro 
//To find a sound struct in a hash with an int key:
struct my_struct *find_sound(int sound_id) {
    struct my_struct *s;

    HASH_FIND_INT(sound_hashtable, &sound_id, s);  /* s: output pointer */
    return s;
}
```
