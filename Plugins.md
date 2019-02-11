<h2>Plugin System</h2>
<p>
<b>Plugins are a way to expand the functionality of JJMumbleBot.</b> <br>
JJMumbleBot comes built-in with the <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/BotCommandsPlugin"><b>BotCommandsPlugin</b></a>, <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/ImagesPlugin"><b>ImagesPlugin</b></a>, and <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/YoutubePlugin"><b>YoutubePlugin</b></a>.
<br>
</p>
<h2>Creating Custom Plugins</h2>
<p>
<b>Plugins are easy to create with the provided **'plugin_template.py'** file.</b> <br>
Every plugin must be named 'Plugin' and derive from the PluginBase class and implement its methods.<br> Using the 'plugin_template.py' file is highly recommended to quickly create functional plugins for JJMumbleBot.<br>
<b> Basic Steps: </b><br>
<ol>
<li>Create a python file and create a class with the name 'Plugin' that derives from the PluginBase class.<br><i>Look at the plugin_template file for more information.</i></li>
<li>Implement all the methods from the **PluginBase abstract class**.</li>
<li>Use the **__init__ constructor** to initialize the plugin.</li>
<li>Use the **process_command** method to process commands from users</li>
<li>Use the **plugin_test** method to create a test call-back during the bot's booting sequence</li>
<li>Use the **quit method** to stop any processes created by the plugin before the bot quits.</li>
<li>Use the **help method** to display help information to the user when requested.<br><i>Go into the **'help.py'** file and add the help command for this plugin to display help information.</i></li>
</ol>
</p>