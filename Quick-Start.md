<h2>Quick Start</h2>

<ol>
<li>Generate a <b>.pem certificate</b> and place it in the bot's root directory.</li>
<li>Setup the <b>config.ini</b> file with the directory paths and server information.</li>
<li>Set the <b>default channel</b> in the config.py file.</li>
<li>Access the <b>admin.txt</b> file in the privileges directory and add administrators separated by commas.</li>
For more information on user privileges, see this: <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/User-Privileges">User Privileges Wiki Page</a>
<li><b>Start the bot!</b></li>
</ol>

<hr>
<h3>How to start the bot:</h3>

Run the bot as a module by running the main folder:<br>
`python3 JJMumbleBot`<br>
This will automatically start the \_\_main\_\_.py script inside which will initialize the bot.<br>

<h3> Available command line arguments: </h3>

-safe: A safe mode that only initializes the bot_commands plugin on startup.<br>
`python3 JJMumbleBot -safe`<br>
-debug: A debug mode that runs extra initialization tests and prints them to the console.<br>
`python3 JJMumbleBot -debug`<br>

<hr>
<h3> A typical run example:</h3>
<b>Console output:</b><br>
<img src="https://user-images.githubusercontent.com/20238115/53282468-0e414200-3706-11e9-8240-242a1c69a919.png"><br>
<b>Config example:</b><br>
<i><b> Please make sure to not surround anything in quotes!</i></b>
<img src="https://user-images.githubusercontent.com/20238115/54485127-c2d40c80-4849-11e9-8ec2-dce031e4557f.png"><br>

<hr>
<b> Refer to the <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/BotCommandsPlugin"><b>Bot Commands Plugin</b></a> for simple bot commands to get started. </b>