## Entering Bot Commands:

<b>Users can enter commands to the bot by typing the Command Token before a command like so:</b><br>
`!help` --> This command shows the list of available plugin help content.<br>
`!help 'plugin_name'` --> This command shows help commands for individual plugins.<br>
`!version` --> This command shows the current bot version.<br>
<b>Please note that commands are CASE-SENSITIVE</b><br>

### Multi-Commands:
<b>There is also support for multi-command inputs which allows you to input multiple commands in a single line like so:</b><br>
`!version ; !about ; !echo test` --> This multi-command calls the !version, !about, and !echo commands.<br>
`!ytsearch songname ; !p 1` --> This multi-command searches youtube for a song and play the first result.<br>
<b>You can set the multi-command limit (commands per input) in the config.ini</b>

### Custom Command Tokens:
<b>You can also change the command token to any single character in your <i>config.ini</i> file.<br>
For example, you can change the token to '~' or '/' so your commands will look like this:</b><br>
`~help` --> This command shows help commands.<br>
`/version` --> This command shows the current bot version.<br>

### Auto-Updater Plugin:
`!checkforupdates 'dependency_name'` --> Checks if the given dependency has an update available.<br>
`!updatedependency 'dependency_name'` --> Updates the given dependency if an update is available.<br>


### Primary Bot Control Plugins: Core Commands and Bot Commands
#### Core Commands: 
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
#### Bot Commands: 
<b>A List Of Bot Commands:</b><br>
`!echo 'message/image'` --> Echoes a message/image in the chat.<br>
`!log 'message'` --> Manually logs a message by an administrator.<br>
`!plugins` --> Displays a list of all the active plugins.<br>
`!make 'channel_name'` --> Creates a channel with the given name.<br>
`!move 'channel_name'` --> Moves to an existing channel with the given name.<br>
`!move default/Default` --> Moves the bot to the default channel stated in the config.ini file.<br>
`!joinme` --> Moves to the users channel.<br>
`!msg 'username' 'message'` --> Anonymously private messages a user from the bot.<br>
`!leave` --> Moves the bot to the default channel.<br>
`!privileges` --> Displays the full user list with privilege levels.<br>
`!setprivileges 'username' 'level'` --> Sets a user's privilege level.<br>
`!addprivileges 'username' 'level'` --> Adds a new user to the user privilege list.<br>
`!blacklist` --> Displays the current list of users in the blacklist.<br>
`!blacklist 'username'` --> Blacklists specific users from using certain plugin commands.<br>
`!whitelist 'username'` --> Removes an existing user from the blacklist.<br>