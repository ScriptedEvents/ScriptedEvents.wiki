Scripted Events allows you to save variables, or values to be used later. As an example, you can select and save one random player, and then use that player in multiple commands. Or you can store a number to use later.

By default, variables defined in one script can be used in any other script. If you are intending to create script-unique variables, it is encouraged to prefix the variable names. On the flip side, since variables can be read and written to from any script, it is possible to create a form of value system by accessing the same variable in multiple different scripts.

Variables are differentiated by two main types: the "Player" variable, which contains player information, and the "Classic" variable, which generates a string of numbers, encompassing everything except player data. They are distinguished during creation because when creating a Classic variable, you utilize the actions "SAVE" and "DELVARIABLE." However, when creating a Player variable, you only use "PLAYERVAR," which contains modes: SAVE, ADD, REMOVE, and DELETE.

Local variables can be used in only one script. They are variables that are attached to a single script, and other scripts will not be aware of them. Therefore, they can be created in multiple scripts, but each of these scripts will perceive the variable as something distinct. Local variables can be created using the actions "LOCAL" and "LOCALPLAYERVAR."

## Variable Actions
### Create
* [SAVE](https://github.com/Thundermaker300/ScriptedEvents/wiki/SAVE) - Creates a variable.
* [LOCAL](https://github.com/Thundermaker300/ScriptedEvents/wiki/LOCAL) - Creates a local variable.

### Delete
* [DELVARIABLE](https://github.com/Thundermaker300/ScriptedEvents/wiki/DELVARIABLE/) - Deletes a previously defined variable.

## Player Variable Actions
* [PLAYERVAR](https://github.com/Thundermaker300/ScriptedEvents/wiki/PLAYERVAR) SAVE - Saves a player to variable ane creates the variable.
* [PLAYERVAR](https://github.com/Thundermaker300/ScriptedEvents/wiki/PLAYERVAR) DELETE - Deletes Variable. Only needed arguments are PLAYERVAR DELETE .{Player_Variable}
* [PLAYERVAR](https://github.com/Thundermaker300/ScriptedEvents/wiki/PLAYERVAR) ADD - Adds a player to variable.
* [PLAYERVAR](https://github.com/Thundermaker300/ScriptedEvents/wiki/PLAYERVAR) REMOVE - Oposite of add removes player from variable.
* [LOCALPLAYERVAR](https://github.com/Thundermaker300/ScriptedEvents/wiki/LOCALPLAYERVAR) - I will not write it 4 times more the same up but only saves data in the script where it was created can’t be used in other scripts.

## Example
The following example pulls a random NTF from a respawn wave, turns them into a Chaos, and shows them a broadcast.
```
# Wait for an NTF respawn wave.
WAITUNTIL {WAVERESPAWNING}
STOPIF {LASTRESPAWNTEAM} = ChaosInsurgency

# Grab one random respawned player and save them as a variable, "INTRUDER".
PLAYERVAR SAVE {INTRUDER} {RESPAWNEDPLAYERS} 1

# Turn them into a CI
SETROLE {INTRUDER} ChaosRepressor

# Show a broadcast
BROADCASTPLAYER {INTRUDER} 10 You're an NTF intruder. Go get 'em tiger!

# Delete the variable so it isn't accidentally re-used later on.
PLAYERVAR DELETE {INTRUDER}

# Removing someone from players in shooting range because he left.
PLAYERVAR REMOVE {Shooting_Range_Players} {SENDER}

# Adding someone to shooting range because he wrote some command.
PLAYERVAR ADD {Shooting_Range_Players} {SENDER}
```