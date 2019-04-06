<h2>Aliases</h2>
<b>
With the introduction of multi-command inputs, I implemented an alias system that can shorten the command call of a long series of commands.

</b><br>
For example:<br>
<b>`!version ; !about`</b> --> This multi-command input will display the version, and about information. <br>
This can be shortened by assigning this series of commands into an alias! <br>
For example:<br>
<b>`!alias botinfo !version | !about`</b> --> This command will register the alias as botinfo. <br>
<b>`!botinfo`</b> --> Now you can call this registered alias as a command, hence shortening the command call! <br>
<br>


<h3> Alias Commands: </h3>

- `!alias 'alias_name' 'commands'` --> Registers a new alias for a series of commands delimited by the '|' symbol.<br>
    For example:<br>
    `!alias example !version | !about | !echo test` --> The commands are separated by the '|' character.<br>
    `!example` --> You can then call the registered alias and it will execute all the commands.<br>

- `!aliases` --> Echoes a list of all registered aliases in the channel chat.<br>
- `!removealias 'alias_name'` --> Removes the registered alias.<br>
- `!clearaliases` --> Removes all registered aliases.<br>

<b> Aliases are stored in the aliases.csv file in the aliases folder. </b> <br>
<b> NOTE: Commands used in aliases will still require the appropriate user privileges! </b> <br>