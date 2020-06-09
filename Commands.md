## Entering Bot Commands:

<b>Users can enter commands to the bot by typing the Command Token before a command like so:</b><br>
`!plugins` --> This command shows the list of available plugins.<br>
`!help 'plugin_name'` --> This command shows help commands for individual plugins.<br>
`!version` --> This command shows the current bot version.<br>

### Multi-Commands:
<b>There is also support for multi-command inputs which allows you to input multiple commands in a single line like so:</b><br>
`!version ; !about ; !echo test` --> This multi-command calls the !version, !about, and !echo commands.<br>
`!yt songname ; !p 1` --> This multi-command searches youtube for a song and play the first result.<br>
<b>You can set the multi-command limit (commands per input) in the config.ini</b>

### Custom Command Tokens:
<b>You can also change the command token to any single character in your <i>config.ini</i> file.<br>
For example, you can change the token to '~' so your commands will look like this:</b><br>
`~help` --> This command shows help commands.<br>
`~version` --> This command shows the current bot version.<br>


### Core Commands: 
Please note that commands provided by built-in plugins are not a part of the core commands.<br>
The built-in plugins' commands can be viewed in their respective wiki pages or through the `!help` commands.<br>

<b>A List Of Core Commands:</b><br>
`!exit/!quit` --> Quits all plugins and shuts down the bot.<br>
`!refresh` --> Quits and restarts all active plugins.<br>
`!reboot/!restart` --> Completely stops the bot and restarts it.<br>
`!safereboot/!saferestart` --> Completely stops the bot and restarts it.<br>
`!help 'plugin_name` --> Displays all the commands available for the given plugin.<br>
`!sleep 'seconds'` --> The command queue sleeps for the given amount of seconds.<br>
`!status` --> Retrieves the current connectivity status of the bot.<br>
`!version` --> Retrieves the current version of the bot.<br>
`!about` --> Retrieves the bot's description provided in the config.ini file.<br>
`!alias 'alias_name' 'command'|'command'|...` --> Registers an alias for single/multi-commands.<br>
`!aliases` --> Echoes a list of all registered aliases in the channel chat.<br>
`!removealias 'alias_name'` --> Removes the registered alias.<br>
`!clearaliases` --> Removes all registered aliases.<br>
`!history` --> Displays the command history.<br>
`!clearhistory` --> Clears the command history.<br>
`!uptime` --> Displays the amount of time the bot has been online.<br>