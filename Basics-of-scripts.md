## Before you start
Make sure you have Scripted Events properly installed:
- Install `ScriptedEvents.dll` from the [latest release on GitHub](https://github.com/ScriptedEvents/ScriptedEvents/releases).
- Put it inside of the `EXILED -> Plugins` folder.
- Restart the server using the `sr` command.
- Check if there is a `ScriptedEvents` folder in the `EXILED -> Configs` folder.

> [!TIP]
> If the `ScriptedEvents` folder is missing, try the following, check if there aren't any errors mentioning Scripted Events.
>
> The most common issue is having an incorrect EXILED version.

> [!NOTE]
> All mentions of folders or files are referencing the server file system.

## Where do I make a script?
After successfully installing Scripted Events, go to `EXILED -> Configs -> ScriptedEvents -> Scripts`.
In this folder, every `.txt` file will be treated as a script and will be able to be ran. 
You can also create more folders inside the `Scripts` folder; scripts from those folders will also work.



## How do I make a script?
Create a `.txt` file in the mentioned folder like `MyScript.txt` - this will be your script.
You can name your script however you want, but we suggest you stick with the "MyScript" name for now, as it will be used throught the tutorial.
Add this to the script to check if it works:
```
PRINT Hello, World!
```

## How do I run a script?
Once the script is present in the mentioned folder, you can use the `run` command. 
> [!NOTE]
> When running the script you dont provide the `.txt` file extension.

If you're on the server itself, use the `run MyScript` command in the ___Remote Admin console___. 
You can also run it from the ___Server console___ by adding `/` before the command, so `/run MyScript`.


## That's it!
### -> Next suggested tutorial: [The `shelp` command](https://github.com/Thundermaker300/ScriptedEvents/wiki/Basics-of-the-shelp-command)
### -> [Join our discord server!](https://discord.com/invite/3j54zBnbbD)