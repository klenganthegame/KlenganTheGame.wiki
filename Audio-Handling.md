# General
## Audio storage
Audio files that should be accessible should be stored at 'res://resources/audio/' (AUDIO_PATH)

## Suported Formats
The usual formats are .wav for sounds and .ogg for music(long audios).

## Audio Buses
Can be added using the 'default_bus_layout.tres'. 
The name of the bus should be added as a constant in the AudioHandler. 
If a sounds should be playable using this bus from the audio handler a regular AduioStreamPlayer must be added to the AudioHandler and the match in the play_in_bus methode should be expanded.


# AudioHandler (& AudioLoader)
## Loading Audio
Godot does not export audio files only the import-files of those audios will remain in the directory. 
Using these and cutting the prefix('.import') will give us paths that can be used to load the original audio files.
These paths all stored in a dictionary with a unique identifier.
The identifier is the path to the audio file without the AUDIO_PATH and its data suffix. All "/" have been exchanged with ".", e.g. "res:/resources/audio/sounds/klengan_hit.wav" will have the key "sounds.klengan_hit".

## Playing Audio
### Playing global audio
Using AudioHandler.play_in_bus(_bus, _sound_name) will play a sound in a global sound player (if an AudioStreamPlayer is added to the AudioHandler and specified in play_in_bus(). 
Since there is only one AudioStreamPlayer per bus, only one sound can be played simultaneously.
The "Master"-bus is NOT suitable for playing sound.

### Playing sounds simultaneous on the same bus
Add an GameAudioPlayer to each scene that should play a sound and use it.

### Playing positional audio
For playing positional Audio use the scene GameAudioPlayer2D.tscn.
Its methode play_sound(_sound) will play the sound dependent on its position inless it has not been disabled in the AudioHandler . 
If that is the case, the call will be delegated to the Audio Loader

### TODO: Playing music
The music player in the AudioHandler will loop through all audios in the AUDIO_PATH/music folder (all with id "music._").
However it can be changed manually like the other busses.


