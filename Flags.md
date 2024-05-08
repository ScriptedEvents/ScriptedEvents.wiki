Scripted Events employs the use of "Flags", which are single line-strings following `!--` that determine certain functionality of the script. Lines that start with a `!--` are skipped over when the script is running, but they are important as they change how the script works.

# Flags
## Admin Event
The `!-- ADMINEVENT` flag prevents the script from running automatically, requiring that it be executed via command only. Additionally, scripts with this flag can be used through the [CedMod Panel](https://github.com/CedModV2/CedMod) (Exiled version only). Courtesy of [@ced777ric](https://github.com/ced777ric) for enabling this compatibility.

## Disable
The `!-- DISABLE` flag disables the script entirely. Scripts with this flag can be read via the "script read" command, but they cannot be executed by any command or by configs.

## Debug
The `!-- DEBUG` flag enables debug logs for the script it is defined in. If the plugin's `debug` config is enabled, this flag will have no functionality as debug logs will be enabled for all scripts.

## Help Reponse
The `!-- HELPRESPONSE` flag is added automatically to files generated via the `HELP <INPUT> FILE` action. This flag makes a file completely undetectable by the plugin.

## No Safety
The `!-- NOSAFETY` flag removes the delay between actions.

## Better Safety
The `!-- BETTERSAFETY` flag does the same as no safety, but instead of removing the delay, it will introduce a 5 millisecond delay.

## Suppress Warnings
The `!-- SUPPRESSWARNINGS` flag disables all non-fatal warnings from command execution.

## Auto Run
The `!-- AUTORUN` flag will make the script enable automatically with no input required.

## Loop
The `!-- LOOP` flag makes the script turn on again after finishing the execution.

## Event
The `!-- EVENT <event name>` flag will execute the script, when the EXILED event under the <event name> is triggered. 
When used, it's possible that variables like `{EVPLAYER}`, `{EVATTACKER}` or `{EVITEM}` will be associated with the script.

## Old GOTOIF
The `!-- OLD-GOTOIF` flag brings back the old GOTOIF functionality. It is not going to be permament, so it's advised to update all scripts accordingly.