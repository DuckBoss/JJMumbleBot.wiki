<b> Note: This information is valid as of v2.1.0 </b>

<h2>Quick Start</h2>

<ol>
<li>Generate a <b>.pem certificate</b> and place it in the bot's root directory.</li>
<li>Create a <b>config.ini</b> file in the root directory using the sample_config.ini file provided in the templates folder.</li>
- Enter the required server information in the Connection_Settings section.<br>
- Set a TemporaryImageDirectory (temporary storage used for images/thumbnails)<br>
- Set a PermanentMediaDirectory (permanent media storage for images/audio)<br>
- Set the LogDirectory (create a directory to store runtime logs in)<br>
- Set the DefaultChannel.<br>
- <b>OPTIONAL:</b> Modify any Plugin Settings you want to in the config.ini file.<br>
- <b>OPTIONAL:</b> Modify any PGUI Settings you want to in the config.ini file.<br>
- <b>OPTIONAL:</b> Modify any web interface settings you want to in the config.ini file.<br>

<i><b>These directories are customizable by the user because plugins and media can take up a lot of space.<br>
For example, a user may want to store their media directories on a separate disk.</b></i> 
<li>Access the <b>privileges.csv</b> file in the privileges directory and add the owner of the bot with a privilege level of 5.<br>You could also add other users manually if you wish to do so.
</li>
<li>Access the <b>privileges.csv</b> file in the privileges directory and add the <b>UserID</b> from your config.ini file with a privilege level of 5.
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
<h3>Config example:</h3><br>
<b>This image might not be up to date, but it provides a general example of the config file</b><br>
<i><b> Please make sure to not surround anything in quotes!</i></b>
<img src="https://user-images.githubusercontent.com/20238115/56076712-20546e00-5da2-11e9-9786-f47294165a56.png"><br>

