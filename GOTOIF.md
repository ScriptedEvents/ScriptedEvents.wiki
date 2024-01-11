The `GOTOIF` action grants logic control in a script.

## Usage
```
GOTOIF <TRUELABEL> <FALSELABEL> <CONDITION>
```
Re-locates the current script position to the indicated TRUELINE if the condition is TRUE, or FALSELINE if the condition is FALSE.

### There is keywords that can be used in `<TRUELINE>`/`<FALSELINE>`:
- NEXT - It will go to Next line without having to use labels
- START - Go to the start of script
- STOP - Stops the script

## Arguments
### True Label
The line to go to, if the condition comes out TRUE.

### False Label
The line to go to, if the condition comes out FALSE.

### Condition
The condition to check. See [the conditions page](https://github.com/Thundermaker300/ScriptedEvents/wiki/Conditions) for more information on conditions.