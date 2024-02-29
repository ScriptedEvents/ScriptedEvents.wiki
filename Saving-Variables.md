Scripted Events allows you to save variables, or values to be used later. As an example, you can select and save one random player, and then use that player in multiple commands. Or you can store a number to use later.

By default, variables defined in one script can be used in any other script. If you are intending to create script-unique variables, it is encouraged to prefix the variable names. On the flip side, since variables can be read and written to from any script, it is possible to create a form of value system by accessing the same variable in multiple different scripts.

## Variable Actions
### Create
* [SAVE](https://github.com/Thundermaker300/ScriptedEvents/wiki/SAVE) - Creates a variable.
* [PLAYERVAR](https://github.com/Thundermaker300/ScriptedEvents/wiki/PLAYERVAR) - Using PlayerVar, you can create a variable containing one or more players and later modify it by adding or removing specific players from the list.

### Delete
* [DELVARIABLE](https://github.com/Thundermaker300/ScriptedEvents/wiki/DELVARIABLE/) - Deletes a previously defined variable.
* [PLAYERVAR](https://github.com/Thundermaker300/ScriptedEvents/wiki/PLAYERVAR) - Using PlayerVar, you can delete a variable.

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