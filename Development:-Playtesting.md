There are a few tricks to help make playtesting easier. This guide will go over each of them.


# General Shortcuts

This is a list of all the keyboard shortcuts when running the game from the editor.
* **[F1]**: Open the _Debug Menu_.
* **[F2]**:  Use a small window size.
* **[F3]**: Use a large window size.
* **[F5]**: Force Sonic to respawn.
* **[SHIFT + F5]**: Force the entire scene to reload.
* **[RIGHT CLICK]**: Enter _Free Camera_ mode.
* **[SHIFT + R]**: Exit _Free Camera_ mode.
* **[EQUALS]**: Enter frame step mode.
* **[P]**: Toggle pausing/exit frame step mode.


# Debug Menu

Press **[F1]** when in-game to open the Debug Menu.

## Debug
* **Draw Rays**: Draws Sonic's collision rays.
* **Shader Compilation**: Toggles shader compilation. Disable this when playtesting for faster loading times (at the cost of stuttering).
* **Cull Stage**: Toggles stage culling. Mostly used for debugging.
* **Unlock Stages**: Ignore the save file and unlock everything.
* **Draw Camera**: Draws the in-game camera's position when in Free Cam Mode.

## Gameplay
* **Skip Countdown**: Skips the countdown at the start of levels. Use this for faster debugging.
* **Infinite Soul**: Toggles whether the soul gauge should be infinite or not.
* **Infinite Rings**: Toggles infinite rings. Enabling this can be helpful when debugging something that requires taking damage, while disabling this immediately resets your ring count to 0.

## Checkpoint
* **Save CKP**: Saves a custom checkpoint
* **Load CKP**: Loads a custom checkpoint, while respawning all stage objects. Note that this is only intended to be used when debugging a single level chunk, and using it across the entire level can lead to objects not loading properly.

## Promo
* **Hide HUD**: Toggles whether the Heads Up Display (Game UI) should be shown.
* **Hide Countdown**: Toggles whether the countdown UI should be shown.
* **Disable Dialog**: Toggles whether dialog triggers should be active.
* **Camera Position**: Sets the _Free Camera_ mode's position.
* **Camera Rotation**: Sets the _Free Camera_ mode's Pitch, Yaw, and Roll in degrees.


# Free Camera Mode
Free Camera mode allows you to move the camera wherever you want. This is useful if you ever need to take screenshots from a particular angle.

_**[RIGHT CLICK]**_ to enter Free Camera mode.
## Controls
* **[WASD]**: Move the camera relative to view (Hold [SHIFT] to temporarily move faster).
* **[QE]**: Move vertically.
* **[MIDDLE CLICK]**: Adjust camera's roll.
* **[RIGHT CLICK]**: Adjust camera's view.
* **[SCROLL WHEEL]**: Increase/Decrease speed.
* **[SHIFT + L]**: Toggle Free Camera lock. Use this if you don't want the free camera to track the player's movements.
* **[SHIFT + R]**: Exit Free Camera mode.


# Using the Editor for Playtesting
The Godot editor provides extra tools that help make playtesting more efficient. This page goes over some of these systems.

## Skip Menus
You can skip the game's menus by directly loading the stage scenes using Godot's File System. Open Godot and navigate to the file browser. All the game's levels are stored in res://area/WORLD/ACT NUMBER/ACT NAME.tscn. For example, the first act of Sand Oasis is stored in "res://area/1 sand oasis/act 1/MainAct.tscn."

Then, instead of pressing "_run project [F5],_" press "_run current scene [F6]_".


# Player Position

Every stage has a node called "_CharacterSpawn_" located in **"Stage -> ActName -> SpawnPosition -> CharacterSpawn"**. Move this node to change the starting spawn position. Side note: SpawnPosition is the default starting position. You can return to it by resetting the CharacterSpawn's "Position" property.

# Changing the Starting Environment

Unfortunately, just moving the starting position isn't enough, as you may end up with incorrect level geometry and stage objects. To fix this, **[RIGHT CLICK]** on the level's "Static" node, then enable "Editable Children" if it is not enabled already. Toggle the visibility of each node under **"Static -> Visuals"** to find the corresponding area. Then check **"Start Enabled"**

