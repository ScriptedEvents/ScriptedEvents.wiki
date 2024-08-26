# This tutorial assumes you know
- **[Basics of the shelp command](https://github.com/ScriptedEvents/ScriptedEvents/wiki/Basics-of-the-shelp-command)** 
- **[Basics of scripts](https://github.com/Thundermaker300/ScriptedEvents/wiki/Basics-of-scripts)**

# What are actions?
Actions are basically like commands in any game. They take some inputs and then do something by themself.

# How do actions work?
It's very simple; the first word (usually capitalized) is the action name, and everything after it are it's arguments.
All arguments are seperated by spaces.

`ACTIONNAME` `ActionArg1` `ActionArg2` `and` `so` `on...`

Let's take a look at the `LIGHTSOFF` action and follow along with it's `shelp` command documentation. 

> [!TIP]
> This tutorial could be outdated.
>
> Use `shelp LIGHTSOFF` command by yourself to verify that the LIGHTSOFF action implementation is still the same.

```
+ LIGHTSOFF +
Turns all the lights off for a given period of time.
Action type: Lights
Usage: LIGHTSOFF <ROOM> <DURATION>

The following inputs can be used to target rooms:
- '*'/'ALL' - Targets ALL rooms
- 'LightContainment' - Targets light containment rooms
- 'HeavyContainment' - Targets heavy containment rooms
- 'Entrance' - Targets entrance rooms

Alternatively, a Room ID can be used. A full list of valid Room IDs (as of 02/08/2024 22:35) follows:
- [1] LczArmory
- [2] LczCurve
- [3] LczStraight
- [4] Lcz914
- [5] LczCrossing
- [6] LczTCross
- [7] LczCafe
- [8] LczPlants
- [9] LczToilets
- [10] LczAirlock
- [11] Lcz173
- [12] LczClassDSpawn
- [13] LczCheckpointB
- [14] LczGlassBox
- [15] LczCheckpointA
- [16] Hcz079
- [17] HczEzCheckpointA
- [18] HczEzCheckpointB
- [19] HczArmory
- [20] Hcz939
- [21] HczHid
- [22] Hcz049
- [23] HczCrossing
- [24] Hcz106
- [25] HczNuke
- [26] HczTesla
- [27] HczServers
- [28] HczTCross
- [29] HczCurve
- [30] Hcz096
- [31] EzVent
- [32] EzIntercom
- [33] EzGateA
- [34] EzDownstairsPcs
- [35] EzCurve
- [36] EzPcs
- [37] EzCrossing
- [38] EzCollapsedTunnel
- [39] EzConference
- [40] EzStraight
- [41] EzCafeteria
- [42] EzUpstairsPcs
- [43] EzGateB
- [44] EzShelter
- [45] Pocket
- [46] Surface
- [47] HczStraight
- [48] EzTCross
- [49] Lcz330
- [50] EzCheckpointHallway
- [51] HczTestRoom
- [52] HczElevatorA
- [53] HczElevatorB


Arguments:
<room>
  Required: YES
  Type: Room List
  The room to flicker the lights off.

<duration>
  Required: YES
  Type: Float (Number)
  The duration of the lights out.
```
While it can be quite intimidating at first, it is very helpful once you know what everything is.

### `Usage: LIGHTSOFF <ROOM> <DURATION>`
This shows us how to use the action. You can see the order in which `<ROOM>` and `<DURATION>` arguments are used.
Let's open your `MyScript.txt` file and add `# LIGHTSOFF <ROOM> <DURATION>` below the `PRINT` action.
```
PRINT Hello, World!

# LIGHTSOFF <ROOM> <DURATION>

```
A pound sign (or a hashtag) `#` represents a comment, which Scripted Events will ignore. This comment will help us better understand how the action works.

First is the action name itself, which we can add right off the bat.
```
PRINT Hello, World!

# LIGHTSOFF <ROOM> <DURATION>
LIGHTSOFF
```

### `Arguments:`
Info under this tag tells us about the arguments and what they represent. Let's look at the first argument.
```
<room>
  Required: YES
  Type: Room List
  The room to flicker the lights off.
```

- It's required, so if we don't provide it we will get an error
- It can only be a list of rooms
- Lights will flicker only in rooms we provide

> [!NOTE]
> This is what will happen if you don't provide all the required arguments:
> ```
> [WARN] [ScriptedEvents] The 'LIGHTSOFF' action requires 2 argument(s) (<room>, <duration>) [Error Code: SE-130] [Run 'shelp SE-130' in server console for more details]
> ```

Fortunately, we don't have to go anywhere else to find what rooms are valid, since all of them are already provided. 

> [!NOTE]
> If something like this is not provided (like e.g. RoleTypeId), you can try to use `shelp <input type>` (so `shelp RoleTypeId`) and see if that works.

Let's say we want to blackout the entire heavy containment zone, in that case we will use HeavyContainment, as specified in the documentation.
```
PRINT Hello, World!

# LIGHTSOFF <ROOM> <DURATION>
LIGHTSOFF HeavyContainment
```

Great! Let's check the next one:
```
<duration>
  Required: YES
  Type: Float (Number)
  The duration of the lights out.
```
We can see that we need a duration, but it doesn't say which unit to use. Fortunately, SE is [SI](https://en.wikipedia.org/wiki/International_System_of_Units) complient, so we use need to use the default time unit, which are seconds.

> [!IMPORTANT]
> There are 2 types of numbers: Ints and Floats
>
> Float numbers represent any number (like 0.314)
>
> Integer numbers represent any WHOLE number (like 69)
>
> Every integer is a float, but not every float is an integer.

Let's say we want the blackout to last for 30 seconds. Your script should now look like this:
```
PRINT Hello, World!

# LIGHTSOFF <ROOM> <DURATION>
LIGHTSOFF HeavyContainment 30
```

Now try running your script to see the lights turn off, and explore other actions using the `shelp` command!

# That's it!
Might we intrest you in something?
### -> [Join our discord server!](https://discord.com/invite/3j54zBnbbD)