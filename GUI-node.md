## All about the GUI node

* [Ready](#ready)
* [Play pressed](#play_pressed)
* [Slot pressed](#slot_pressed)


***

### Ready
The ready function has 2 modes of operation one for the Main Menu and one when [Gameplay](Gameplay) is active.

**Shared**

Makes sure that only the main menu is shown and runs the `set_labels()` helper function that changes the text on 'Play' and 'Quit' labels if in game.

**Main Menu**

Starts the main menu music and runs [`SaveManager.load_prefs()`](SaveManager#load_prefs)

**Gameplay**

Defaults current level to "Level0" then checks if [`Globals.game_data`](Globals#game_data) has an entry for the level and updates current level if found  
Waits for 0.1 seconds | _Wait needed for [Gameplay](Gameplay) to be ready_  
Runs [`Gameplay.portal()`](Gameplay#portal) using the return value of [`Globals.process_lvl()`](Globals#process_lvl) using `curr_lvl` | _current level_   
Stores a reference to the player and samantha nodes inside [Gameplay](Gameplay) |  _No use found_

***


### Process
**Current implementation of process is unnecessary need to review**

Checks if GUI is shown and pauses the game if true  
Checks value of Resolution setting menu and value of Audio volume settings menu

***

### Input
GUI handles input for deleting save files using [`SaveManager.del_data()`](SaveManager#del_data)


***

### Play_pressed
Updates Save slot information first loading save data by [SaveManager.load_data()](SaveManager#load_data)  
Checks for valid name and if found updates Slot label to the name and level name

***

### Slot_pressed
When a save slot is pressed it set's [`Globals.cur_save`](Globals#cur_save) to the slot number  
and runs the helper function of `_on_CharName_text_entered()` using the name found in [`Globals.game_data`](Globals#game_data) if a save is loaded or asks the user to input a name.

**On char name entered**

This helper function changes the scene to [Gameplay](Gameplay) if is run from the MainMenu does nothing otherwise | _this should never run outside of Main Menu_

***

### TODO remaining GUI