The `LOCAL` action grants local variable control in a script. See [Saving Variables](https://github.com/Thundermaker300/ScriptedEvents/wiki/Saving-Variables) for more information.

## Usage
```
LOCAL <VARIABLENAME> <VALUE>
```
Saves a new variable. The new variable will not be changed at all until it is re-defined or removed. The variable workes only in script it was created in.

The variable can’t be deleted:
```
😂┃ꜱᴀꜱᴋʏč┃😂 — Today at 11:54 AM
can local variable be deleted with DELVARIABLE?

Andrzejki — Today at 12:02 PM
why the duck would you need to delete it
```

## Arguments
### VariableName
The name of the new variable. Braces, if not provided, will be added automatically.

### Value
The contents to be stored as a variable. Math and [variables](https://github.com/Thundermaker300/ScriptedEvents/wiki/Variables) can be used here. If the value is a number/variable converted to a number, or a math equation, it will be stored as a number and can be used in number-related parameters of other actions.