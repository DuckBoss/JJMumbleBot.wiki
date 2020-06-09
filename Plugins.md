<h2>Plugin System</h2>
<p>
<b>Plugins are a way to expand the functionality of JJMumbleBot.</b> <br>
JJMumbleBot comes built-in with the <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/BotCommandsPlugin"><b>BotCommandsPlugin</b></a>, <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/ImagesPlugin"><b>ImagesPlugin</b></a>, <a href="https://github.com/DuckBoss/JJMumbleBot/wiki/YoutubePlugin"><b>YoutubePlugin</b></a> and more.
<br>
<br>
Plugins can also be added in at runtime when the bot is running as long as the plugin does not have any errors or dependencies that require reloading the bot. Modifying existing plugins will require the bot to be restarted.
</p>
<h2>Creating Custom Plugins</h2>
<p>
<b>Plugins are easy to create with the provided 'plugin_template.py' file.</b> <br>
Every plugin must be named 'Plugin' and derive from the PluginBase class and implement its methods.<br> Using the 'plugin_template.py' file is highly recommended to quickly create functional plugins for JJMumbleBot.<br>
<b> Basic Steps: </b><br>
<ol>
<li>Create a python file and create a class with the name 'Plugin' that derives from the PluginBase class.<br><i>Look at the plugin_template.py file for more information.</i></li>
<li>Implement all the methods from the <b>PluginBase abstract class</b>.</li>
<li>Use the <b>__init__ constructor</b> to initialize the plugin.</li>
<li>Use the <b>process_command method</b> to process commands from users</li>
 - You're provided with the user's text in every plugin to use.<br>
 - If you need to reference the mumble instance, use the instance from the GlobalMods class in the global_access script.<br>
 - I also suggest importing the utils.py file to every plugin because it has a lot of helper methods.
<li>Use the <b>plugin_test method</b> to create a test call-back during the bot's booting sequence</li>
<li>Use the <b>quit method</b> to stop any processes created by the plugin before the bot quits.</li>
<li>Use the <b>help method</b> to display help information to the user when requested.<br><i>Go into the <b>'help.py'</b> file and add the help command for this plugin to display help information.</i></li>
<li>Use the <b>is_audio_plugin method</b> to mark the plugin as an audio plugin if it processes audio.<br><i>Return true if it uses audio processes, or false if it doesn't</i></li>
<li>Use the <b>get_plugin_version method</b> to display the plugin version to the user when requested.<br><i>Go into the <b>'help.py'</b> file and add the help command for this plugin to display the plugin version.</i></li>
</ol>

<b>Take a look at the built-in plugins to get a good idea of how the plugin-system works.</b> <br>
<b>The uptime plugin is the simplest plugin that is easy to understand and great to use as a reference.</br>
</p>

<h3> Extra plugin repository: </h3>
<a href="https://github.com/DuckBoss/JJMumbleBot-PluginLibrary">JJMumbleBot-PluginLibrary</a>
<br>
<br>
<b> Current Template Version : 2.0.0 </b>