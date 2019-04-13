<b> Note: This information is valid as of v1.7.0 </b>

<h2>Quick Start</h2>

<ol>
<li>Generate a <b>.pem certificate</b> and place it in the bot's root directory.</li>
<li>Setup the <b>config.ini</b> file with the directory paths and server information.</li>
- Enter the required server information in the Connection_Settings section.<br>
- Set a TemporaryImageDirectory (temporary storage used for images)<br>
- Set a PermanentMediaDirectory (permanent media storage)<br>
- Make an 'images' and 'sound_board' folder inside the PermanentMediaDirectory for the images/soundboard plugins.<br>
- Set the LogDirectory (create a directory to store runtime logs in)<br>
- Modify any Plugin/Main settings you want to in the config.ini file.<br>
<i><b>These directories are customizable by the user because plugins and media can take up a lot of space.<br>
For example, a user may want to store their media directories on a separate disk.</b></i> 
<li>Set the <b>default channel</b> in the config.ini file.</li>
<li>Access the <b>privileges.csv</b> file in the privileges directory and add the owner of the bot with a level of 5.<br>You could also add other users manually if you wish to do so.
</li>
<li><b>OPTIONAL:</b> Access individual plugin privileges csv files if you want to change any command user privilege requirements</li>
For more information on user privileges, see: <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/User-Privileges">User Privileges Wiki Page</a>
<li><b>Start the bot!</b></li>
</ol>

<hr>
<h3>How to start the bot:</h3>

Run the bot as a module by running the main folder:<br>
`python3 path/to/JJMumbleBot`<br>
This will automatically start the \_\_main\_\_.py script inside which will initialize the bot.<br>

<h3> Available command line arguments: </h3>

-safe: A safe mode that only initializes the bot_commands, help, and uptime plugins on startup.<br>
`python3 path/to/JJMumbleBot -safe`<br>
-debug: A debug mode that runs extra initialization tests and prints them to the console.<br>
`python3 path/to/JJMumbleBot -debug`<br>
-quiet: A quiet mode that suppresses most print messages to the console. This is useful while running on a headless server.<br>
`python3 path/to/JJMumbleBot -quiet`<br>
-verbose: A verbose mode that prints the extra initialization and processes console outputs.<br>
`python3 path/to/JJMumbleBot -verbose`<br>

<h3> Entering bot commands: </h3>

<b>Users can enter commands to the bot by typing the Command Token before a command like so:</b><br>
`!help` --> This command shows help commands.<br>
`!version` --> This command shows the current bot version.<br>
<b>With v1.5.0+ there is also support for multi-command inputs which allows you to input multiple commands in a single line like so:</b><br>
`!version ; !about ; !echo test` --> This multi-command calls the !version, !about, and !echo commands.<br>
`!yt songname ; !p 1` --> This multi-command searches youtube for a song and play the first result.<br>
<b>You can also change the command token to any single character in the config.ini file.<br>
For example, you can change the token to '~' so your commands will look like this:</b><br>
`~help` --> This command shows help commands.<br>
`~version` --> This command shows the current bot version.<br>

<b> Refer to the <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/BotCommandsPlugin"><b>Bot Commands Plugin</b></a> for simple bot commands to get started. </b>
<hr>
<h3> F.A.Q: </h3>
<a href="https://github.com/DuckBoss/JJMumbleBot/wiki/F.A.Q.">F.A.Q. Page</a>

<hr>
<h3> A typical run example:</h3>
<b>Console output:</b><br>
<img src="https://user-images.githubusercontent.com/20238115/53282468-0e414200-3706-11e9-8240-242a1c69a919.png"><br>
<b>Config example:</b><br>
<i><b> Please make sure to not surround anything in quotes!</i></b>
<img src="https://user-images.githubusercontent.com/20238115/55675040-9fb9dd00-588a-11e9-8012-c2c8766a1d21.png"><br>

