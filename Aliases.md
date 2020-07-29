<h2>Aliases</h2>
<b>
With the introduction of multi-command inputs, I implemented an alias system that can shorten the command call of a long series of commands.
</b>

### Simple Example
<b>`!setalias botinfo (version) | (about)`</b> --> This command will register the alias as botinfo. <br>
<b>`!botinfo`</b> --> Now you can call this registered alias as a command, hence shortening the command call! <br>
<br>

### Alias Commands
- `!setalias 'alias_name' 'commands'` --> Registers a new alias for a series of commands delimited by the '|' symbol. Make sure that command names are within brackets.<br>
    For example:<br>
    `!alias example (version) | (about) | (echo) test` --> The commands are separated by the '|' character, with each command in brackets.<br>
    `!example` --> You can then call the registered alias and it will execute all the commands.<br>
- `!aliases` --> Echoes a list of all registered aliases in the channel chat.<br>
- `!removealias 'alias_name'` --> Removes the registered alias.<br>
- `!clearaliases` --> Removes all registered aliases.<br>

<b> General aliases are stored in the global_aliases.csv file in the cfg folder. </b> <br>
<b> Plugin specific aliases are stored in the aliases.csv file in that plugin folder. </b> <br>
<b> NOTE: Commands used in aliases will still require the appropriate user privileges! </b> <br>