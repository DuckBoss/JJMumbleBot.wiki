## Entering Bot Commands:

<b>Users can enter commands to the bot by typing the Command Token before a command like so:</b><br>
`!help` --> This command shows help commands.<br>
`!version` --> This command shows the current bot version.<br>

### Multi-Commands:
<b>With v1.5.0+ there is also support for multi-command inputs which allows you to input multiple commands in a single line like so:</b><br>
`!version ; !about ; !echo test` --> This multi-command calls the !version, !about, and !echo commands.<br>
`!yt songname ; !p 1` --> This multi-command searches youtube for a song and play the first result.<br>
<b>You can also change the command token to any single character in the config.ini file.<br>
For example, you can change the token to '~' so your commands will look like this:</b><br>
`~help` --> This command shows help commands.<br>
`~version` --> This command shows the current bot version.<br>

<b>You can set the multi-command limit (commands per input) in the config.ini</b>

### Core Commands: 
Please note that commands provided by built-in plugins are not a part of the core commands.<br>
The built-in plugins' commands can be viewed in their respective wiki pages or through the `!help` commands.<br>

<b>A List Of Core Commands:</b><br>
`!refresh` --> Quits and restarts all active plugins.<br>
`!sleep 'seconds'` --> The command queue sleeps for the given amount of seconds.<br>
`!exit/!quit` --> Quits all plugins and shuts down the bot.<br>
`!status` --> Retrieves the current connectivity status of the bot.<br>
`!version` --> Retrieves the current version of the bot.<br>
`!system_test` --> Checks all active plugin callbacks.<br>
`!about` --> Retrieves the bot's description provided in the config.ini file.<br>
`!alias 'alias_name' 'commands'` --> Registers a new alias for a series of commands delimited by the '|' symbol.<br>
`!aliases` --> Echoes a list of all registered aliases in the channel chat.<br>
`!removealias 'alias_name'` --> Removes the registered alias.<br>
`!clearaliases` --> Removes all registered aliases.<br>
