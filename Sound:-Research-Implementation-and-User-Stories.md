# Welcome to the Sound Wiki
The following wiki will document the progress of implementing sound. 

## User Stories
1. As a player, I want audio that will enhance the story-telling experience by having appropriate soundtracks and sound effects for various elements of the game. (JIG)

## Sound Library Research
### 1. PortAudio
PortAudio is an open-source API that supports the development of audio programs across many platforms such as Windows, macOS, and Linux. PortAudio also other functionalities that may prove useful outside of the playback of audio, but that is currently beyond the scope of this initial research. Compiling the PortAudio library creates a dynamically linked library that allows us to utilize the many functions, structs, and definitions. The repository also contains many sample programs that allow the user to generate executable files that playback sound.

Some of the initial difficulties began with the unclear tutorial instructions. Visual or video aids would have been a huge help. Another drawback was the need to use Visual Studio to build the PortAudio library for Windows users. Visual Studio is a very large (~20GB) program therefore downloading Visual Studio may not be ideal. However, PortAudio is currently maintained by a community of developers and the PortAudio API was through documentation. The next step would be to familiarize the structs and functions within PortAudio to develop a greater understanding of PortAudio's capabilities. 

Repository: https://github.com/PortAudio/portaudio

Tutorial: http://files.portaudio.com/docs/v19-doxydocs/tutorial_start.html

Documentation: http://files.portaudio.com/docs/v19-doxydocs/portaudio_8h.html

Sample Programs: http://files.portaudio.com/docs/v19-doxydocs/group__examples__src.html

### 2. Libsoundio

https://github.com/andrewrk/libsoundio

I think the library just standardizes all the different sound drivers into the same API. A sound driver converts ‘raw signals’ into a format that can be understood by speakers, and the library enables you to program using the same API regardless of the sound driver (e.g. mac, windows, linux can have different sound drivers).  
It supports the following backends, though I’m not sure what that means (is it the driver?):

JACK

PulseAudio

ALSA

CoreAudio

WASAPI

Dummy (silence)

https://jackaudio.org/

https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/CoreAudioOverview/Introduction/Introduction.html

### 3. SDL
SDL is a widely used library that allows access to many features such as video and audio. The SDL wiki provided useful information regarding documentation, installation, and tutorials which aided in building the library in Visual Studio. The library was tested by making a simple project using the SDL_INIT_EVERYTHING function which initialized the timer, audio, video, joystick, haptic, controller, and events subsystems. 

SDL is a potential sound library we may want to use because of the ease of building the SDL library, the abundance of information on SDL, and previous research on SDL implementation for chiventure. Moving forward, we may want to look at source code and identify how we can implement audio to code that is currently being used by chiventure.

Repository: https://github.com/libsdl-org/SDL

Tutorial: https://wiki.libsdl.org/Tutorials

Documentation: https://wiki.libsdl.org/CategoryAPI


