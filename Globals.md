## Globals

***

### Cur_save
Stores the save slot that's currently being used

***

### Game_data
Saves the game data for each slot using this template

```
"newgame" : true,
		"name" : null,
		"data" : {
			"checkpoint": null,
			"plr_stats" : null,
			"plr_inv" : null,
			"plr_quests" : null,
			"plr_lvl" : null,
			"allies" : {
				"samantha" : null,
			},
```


***

### Process_lvl
Translates Level id to a proper name if found.