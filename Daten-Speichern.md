# GameSaver
For saving the data we use the singleton GameSaver.gd
This singleton is also used to represent the global variables.
The `GameSaver` script has an object of the `Settings` class that represents the settings and an object of the Profile class that represents the game data.

# How to save Data?

store the Data into the objects `settings` and `profile` then call the method `save_game()`

# How to load the Data?
call the method `load_game()` and the data will be saved into the objects `settings` and `profile`


# Classes

## Settings
`master_sound`

`music_sound`

`ambient_sound`

`sfx_sound`

`rumble`

## SaveProfile
`life`

`max_life`

`score`

`weapons`

`lastlevel`

`last_boss_defeated`

`saved_checkpoint`
