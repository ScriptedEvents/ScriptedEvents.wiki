## What is the `shelp` command?
`shelp` is a very special command which every Scripted Events user should know. 
It allows you to get documentation about actions, variables, enums and more!

> [!IMPORTANT]
> You do not have to know what actions, variables or enums are for now. Just recognize the patterns and come back later once you need to refresh your knowledge.


## How to use `shelp`?
It's very simple. Just run the `shelp` command in your **server** console (**not RemoteAdmin**). There are 2 things that can happen:

1. A text file will open up on your screen (the desired effect)

2. A text file will be created, but not opened. 

When this happens, you will have to manually go to the specified location of the file in the server file system. This can be found in the error it generates:
```
File was created successfully, but an error occurred when opening external text editor (likely due to permissions). 
File will expire in 5 minutes and is located at: /home/container/.config/EXILED/Configs/ScriptedEvents/HelpCommandResponse.txt.
```
This is something you will have to do all the time when using the `shelp` command.

> [!TIP]
> The `shelp` command is used only in the server console. If you want to use it in Remote Admin, you can use the `act help` command, since HELP is an action.

> [!NOTE]
> All of the showcased generated files below will end in `...`, this means that there is more content beyond what is shown.

## `shelp` - ENTIRE DOCUMENTATION
`shelp generate` will generate and open a `generator_config.txt` file. **Please read the error message if this is not the case.**

This file is the config where you can select if you want specific things to generate. The file generated should look similar to this:
```
# Please change each 'y' to a 'n' if you do not want the associated files generated. More files = more space taken up on PC.

# Whether or not to generate pre-written SE tutorials.
generate_tutorials: y

# Whether or not to generate documentation for actions.
generate_actions: y
...
```

You can then run the `shelp gdone` command, which will generate the documentation in the `Documentation` folder.

> [!NOTE]
> The documentation does not regenerate after a plugin version update. You will be prompted to regenerate the documentation by hand.


## `shelp` - ALL ACTIONS
`shelp list`, `shelp act`, `shelp actions` will generate a list of all actions. Every action found there can be also shelped!

The file generated should look similar to this:
```
List of all actions. For more information on each action, run the HELP <ACTIONNAME> action (or shelp <ACTIONNAME> in the server console).

== Broadcast Actions ==
CLEARBROADCASTS : Clears all broadcasts for specified player(s).
HINT : Broadcasts a hint to specific player(s).
COUNTDOWN : Displays a countdown on the player(s) screens (using broadcasts).
BROADCAST : Broadcasts a message to specific player(s).

== C.A.S.S.I.E Actions ==
CASSIEPLAYER : Makes a cassie announcement for specified players.
...
```

## `shelp` - SPECIFIC ACTION INFO
`shelp ActionName` (where `ActionName` is the name of the action) will generate documentation about the specified action.

The file generated for `BROADCAST` action should look similar to this:
```
+ BROADCAST +
Broadcasts a message to specific player(s).
Action type: Broadcast
Usage: BROADCAST <PLAYERS> <DURATIONSECONDS> <MESSAGE>


Arguments:
<players>
  Required: YES
  Type: Player List
...
```

## `shelp` - ALL VARIABLES
`shelp listvar`, `shelp vars`, `shelp variables` will generate a list of all variables. Every variable found there can be also shelped!

The file generated should look similar to this:
```
An asterisk [*] before the name of a variable indicates it also stores players, which can be used in numerous actions such as SETROLE.

+ Chances +
{RANDOM} - Returns a random number from provided range.

+ Escapes +
[*] {ESCAPES} - Players which have escaped the facility.

+ Filters +
[*] {FILTER} - Filters a player variable by a certain type.
...
```

## `shelp` - SPECIFIC VARIABLE INFO
`shelp VariableName` (where `VariableName` is the name of the variable) will generate documentation about the specified variable.

The file generated for `{INROOM}` variable should look similar to this:
```
Name: {INROOM}
Description: The amount of players in the specified room.
Stores Players: YES
Usage: {INROOM:ROOMTYPE}
Variable Type: Numerical

Arguments:

[roomType]
  Required: NO
...
```

## `shelp` - ALL ENUMS
`shelp enums` will generate a list of all enums. Every enum found there can also be shelped!

The file generated should look similar to this:
```
Enums are, at the basic level, 'options' in code. Different 'Enum' inputs are required for various actions, such as roles, items, etc.
Type 'shelp <enum name>' to see each different enum's valid options.

RoleTypeId - The list of valid in-game roles.
Team - The list of valid in-game teams.
ItemType - The list of valid in-game items.
...
```





## `shelp` - SPECIFIC ENUM INFO
`shelp Enum` (where `Enum` is the name of the enum) will generate documentation about the specified enumerated type.

The file generated for `RoleTypeId` variable should look similar to this:
```
Name: RoleTypeId
The list of valid in-game roles.

Options:
0 - Scp173
1 - ClassD
2 - Spectator
3 - Scp106
4 - NtfSpecialist
5 - Scp049
...
```

## That's it!
### -> Next suggested tutorial: [Basics of actions](https://github.com/ScriptedEvents/ScriptedEvents/wiki/Basics-of-actions)
### -> [Join our discord server!](https://discord.com/invite/3j54zBnbbD)