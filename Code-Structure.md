# addons
Containsaddons used in the project.

# docs
Docs (required)

# resources
Resources used in the project.

## audio
All Audio Files used in the project, cathegorized into:
* ambient
* music
* sounds

## fonts
The fonts used in the project.

## shader
The shaders used in the project.

## sprites
All graphics for the project
* ambient: Textures used for lighting and manipulating it in the enviroment
* backgrounds: Big Panels used for enhancing the back- and foreground
* characters: Contains a folder for every character which contain all sprites for the respective character cathegorized in separate folders by each animation/state (e.g. attack)
* items: Textures for Items
* objects: Graphics for small (static) entities, weapons and such

## ui
* icons: All small icons and smaller images.
* theme: The main theme (ktg_theme.tres), other themes and folders with textures for these

# scenes
Scenes with their scripts

## characters
All Characters (NPCs & Player) and Scripts implementing attacking.
### enemys
A folder for every enemy each containing the base scene and script for this enemy and a folder with the enemys FSM and states.
### finite_state_machine
The finite_state_machine (FSM) base implementation usedby the characters
### klengan
* The Klengan-Scene and script
* A Folder with scenes for his weapons/attacks(like harpune)
* fsm containing the KlenganStateController and all States for the FSM (use inheritance!!!)

## items
Everything related to Items and Inventory

## levels
* The level-base-scene
* A folder named by the level number, containing the Level with number (inherited from the base-scene) (path example: "res://scenes/levels/0/Level_0.tscn")
* The folder "playground" containing test level(s)

## objects
* A folder Interactables containing all objects/props that can be interacted with (e.g. Lights, Doors, InspectAreas)
* props: objects that cannot be interacted with but are used frequently

## ui
* panels: Non-screen-filling UI elements such as WeaponSelection or the PauseMenu
* screens: Screen-filling UI scenes such as the MainMenu, Credits, ... stored in individual folders with their related (sub-)scenes
* ui_elements: All ui base elements such as Buttons, Silders. Usually they are the base scenes enhanced with sounds and the game-theme


# scripts
Only(!) .gd-scripts
* data: scripts that hold game information like settings
* file_io: Scripts for storing and loading
* handler: scripts for handling/using resources (e.g. audio, rumble)

# ***Conventions***
* All folders must be in snake_case
* All scripts and scenes must be in SnakeCase
* All scenes and their scripts should be named the same and should have descriptive names
* All Names must be unique
* Keep all closely related scripts and scenes close to each other